# AI Interview Notes: RAG Knowledge Base

> **Source:** project, HealthCore knowledge base (4Geeks Academy, 2026): coordinators ask a question and get an answer from four company documents. The code is in the same monorepo as the *Inventory Management* API, which I was restructuring when I wrote these notes.
> **Stack:** Python, OpenAI (`text-embedding-3-small`, `gpt-4o-mini`), Qdrant.
> **Only new knowledge.** Builds on: the *Inventory Management* architecture notes, which cover why this pipeline is separate from the API.
> Snippets come from `data/process/rag.py` and `data/pipelines/rag.py`. I tested the Qdrant behaviour with Qdrant in memory and made-up vectors, without calling OpenAI.

## Contents

1. RAG: two pipelines, one writes and one reads
2. The embedding model and the collection belong together
3. Running the indexing again: stable ids and old chunks
4. A function that deletes must say so

---

### 1. RAG: two pipelines, one writes and one reads

**RAG** (Retrieval-Augmented Generation) means: first **find** the texts that fit the question, then let the model **write** an answer from them. The model doesn't need to know the company's rules. It gets them with each question.

An **embedding** is a list of numbers that stands for the meaning of a text. Texts with a similar meaning get similar numbers. **Qdrant** is a vector database: it stores them and finds the closest ones.

**Pipeline 1, indexing.** It runs before anyone asks, and again when a document changes:

```mermaid
flowchart TD
    A["Documents"] --> B["setup()"]
    B --> C["split_blocks()"]
    C --> D["merge_intro_blocks()"]
    D --> E["chunk_document()"]
    E --> F["Add metadata"]
    F --> G["embed()"]
    G --> H["OpenAI Embedding Model"]
    H --> I["1536-dimensional vector"]
    I --> J["PointStruct"]
    J --> K["Qdrant upsert()"]
    K --> L[("healthcore_knowledge")]
```

(In the code, `chunk_document()` calls the two functions above it and adds the metadata. The diagram shows the order in which the work is done.)

A **chunk** is one small piece of a document, here one section. The four documents give 4 + 3 + 3 + 4 = 14 chunks.

**Pipeline 2, retrieval and answer.** It runs for each question:

```mermaid
flowchart TD
    A["Question"] --> B["embed()"]
    B --> C[("Qdrant: 5 closest chunks")]
    C --> D["Keep scores of 0.3 or more"]
    D --> E["Context + Question + System Prompt"]
    E --> F["generate_answer()"]
    F --> G["OpenAI Generation Model"]
    G --> H["Final answer"]
```

(The first four boxes were cut off in my source, so I filled them in from the code.)

```python
def retrieve(query: str, *, k: int = 5, min_score: float = MIN_SCORE) -> list[dict]:
    """Return the payloads of the top-k chunks whose score is >= min_score."""
    hits = _search(embed(query), k)
    results = []
    for hit in hits:
        if hit.score >= min_score and hit.payload:
            results.append(hit.payload)
    return results


def query(question: str) -> str:
    context = retrieve(question)
    return generate_answer(question, context)
```

**Why a minimum score?** A vector search always returns the *closest* chunks, even when nothing fits. Without a limit, a question about the weather would still get five policy texts. With no chunk left, the prompt tells the model to say that it doesn't have enough information.

**Interview Q:** *What is RAG, and why not just ask the model?*

The model doesn't know private or new documents, and it may invent an answer. RAG finds the right passages first and tells the model to answer only from them. When a policy changes, I index the document again. No training is needed.

**Interview Q:** *Does RAG stop a model from making things up?*

It reduces it, but doesn't stop it. The search can miss the right chunk, and the model can still misread the text. So I use a minimum score, a strict prompt that allows "I don't know", and test questions that measure the search.

---

### 2. The embedding model and the collection belong together

The question and the documents must use the **same embedding model**. Numbers from two models can't be compared, just like a position on two different maps.

```python
EMBEDDING_MODEL = os.getenv("EMBEDDING_MODEL", "text-embedding-3-small")
VECTOR_SIZE = 1536
```

**The problem:** the model can be changed in `.env`, but the size is fixed in the code. Someone changes the model and nothing reminds them of the rest.

| New model | What happens |
|---|---|
| Vectors of a **different** size | An error: `Vector dimension error: expected dim: 1536, got 3072` |
| Vectors of the **same** size | **No error.** The search returns wrong results |

The second case is worse, because nobody notices. In both cases the fix is the same: create a new collection and index all documents again.

**How to make it safer:** keep the model, the size and the collection name together in one config, and put the model into the collection's name, for example `healthcore_knowledge_3_small`. A new model then can't be mixed with old vectors by mistake.

`embed()` is one function that both pipelines import, so they can't use different models by accident.

**The generation model is independent.** It only reads text, so it can be changed without indexing again.

**Interview Q:** *You switch to a better embedding model. What else must change?*

All stored vectors. I create a new collection with the right size, index every document with the new model, test the search quality, and then switch the app over. The minimum score must be tuned again too, because each model gives different scores.

---

### 3. Running the indexing again: stable ids and old chunks

Indexing runs many times, so running it twice must not create doubles. The id is calculated from the chunk's place:

```python
def point_id(chunk: dict) -> str:
    """Deterministic UUIDv5 from source_document + section + chunk_index."""
    key = f"{chunk['source_document']}|{chunk['section']}|{chunk['chunk_index']}"
    return str(uuid.uuid5(uuid.NAMESPACE_URL, key))
```

`uuid4()` is random. **`uuid5()`** gives the same id for the same text. And **upsert** means "insert, or replace if the id exists". So a changed text replaces the old one.

**But upsert never deletes.** I removed one section from a document and ran the indexing again:

| Step | Chunks written | Points in Qdrant |
|---|---|---|
| First run | 14 | 14 |
| Second run, nothing changed | 14 | 14 |
| Third run, one section removed | 13 | **14** |

The removed section was still in the database, and a search still found it. For a clinic that means: the assistant answers from a rule that no longer exists.

**The fix:** delete a document's points before writing its new ones:

```python
# General example (not in my project yet)
qdrant_client.delete(
    collection_name=COLLECTION_NAME,
    points_selector=FilterSelector(filter=Filter(must=[
        FieldCondition(key="source_document", match=MatchValue(value="referral-process"))
    ])),
)
```

With this step, the last run left 13 points.

**Interview Q:** *A policy was deleted from the documents, but the assistant still quotes it. Why?*

The old chunk is still in the vector database. Upsert only adds and replaces. The indexing must also remove chunks whose source is gone: delete by document before writing, or compare the stored ids with the new ones.

---

### 4. A function that deletes must say so

```python
def create_collection() -> None:
    """(Re)create the collection with the embedding size and cosine distance."""
    if qdrant_client.collection_exists(COLLECTION_NAME):
        qdrant_client.delete_collection(COLLECTION_NAME)
    qdrant_client.create_collection(...)
```

The name says "create", but it also **deletes** everything that was there. Today it's safe, because `setup()` calls it only when the collection doesn't exist. The next person who calls it may read only the name.

```python
# General example: two names, two promises
def ensure_collection_exists() -> None: ...   # safe to call at any time
def recreate_collection() -> None: ...        # deletes all points first
```

The same thinking applies to `delete` vs `suspend`, or `reset_database()`: the dangerous part must be in the name.

**Prompts deserve their own place too.** The system prompt is a long text with business rules. In its own file, such as `rag_prompts.py`, a change to it is easy to see in Git, to review and to test.

**Interview Q:** *What makes a good function name?*

It says what the function does, including side effects. If it deletes, sends or charges something, the name says so. When a name needs "and", the function often has two jobs and should be split.
