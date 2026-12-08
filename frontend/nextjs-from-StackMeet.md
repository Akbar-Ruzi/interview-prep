# Interview Notes: Next.js Rendering and Config

> Every snippet is from my project (StackMeet, a developer events app: Next.js 16, React 19, TypeScript, Mongoose 8, Auth.js v5), shortened where needed.
> Snippets marked **Planned fix** show the fix I would make. They aren't in the project yet.
> For each concept: what it is, the project code, and a likely interview question.
> Other notes from this project: [Next.js API and server code](../backend/nextjs-api-from-StackMeet.md), [Authentication and authorization](../auth/auth-from-StackMeet.md) and [MongoDB and Mongoose](../databases/mongodb-mongoose-from-StackMeet.md).

## Contents

- [TypeScript](#typescript)
  1. The `satisfies` operator
  2. A generic filter function: `<T extends Shape>(items: T[]): T[]`
  3. Search filter logic: normalize input, OR inside a filter, AND between filters
  4. Upcoming events: compare date strings, sort with `localeCompare`
- [Filters in the URL](#filters-in-the-url)
  5. Filter pills as links: `URLSearchParams`, `?mode=` and `aria-current`
- [Next.js rendering and config](#nextjs-rendering-and-config)
  6. `cacheComponents`: "Uncached data was accessed outside of `<Suspense>`"
  7. Server rendering: the home page events arrive in the HTML
  8. Using `rewrites` as a reverse proxy for analytics
- [React hooks](#react-hooks)
  9. `useDropdownMenu`: click or tap outside, a close button, focus and arrow keys in a custom hook
- [React components](#react-components)
  10. `AuthPanel`: one form for two tabs, a typed input wrapper, and an auth check first
- [Forms](#forms)
  11. Create event: a multi-step form with React Hook Form and Zod
  12. React Hook Form: key concepts and when each API re-renders
  13. Zod: schemas, parsing, refinements and inferred types
- [Async Server Components](#async-server-components)
  14. The event page: an async Server Component, `Promise.all`, `<Suspense>` and an explicit return type
- [TypeScript unions](#typescript-unions)
  15. `never` in an exclusive union, and discriminated unions
- [TypeScript function parameters](#typescript-function-parameters)
  16. Typing a destructured parameter: `{ exempt }: { exempt: boolean }`
- [The current time under `cacheComponents`](#the-current-time-under-cachecomponents)
  17. "Used `new Date()` before accessing request data": when `Promise.all` starts work too early
- [A reusable confirm dialog](#a-reusable-confirm-dialog)
  18. `useConfirmDialog`, `ConfirmDialog` and the button that joins them: logic in a hook, markup in a component
- [`notFound()`, `redirect()` and `never`](#notfound-redirect-and-never)
  19. The edit event page: functions that return `never`, and how they narrow types

---

## TypeScript

### 1. The `satisfies` operator

`satisfies` checks a value against a type without changing the value's inferred type. A wrong or misspelled field is a compile error.

```ts
return { success: false, message: 'Email is required.' } satisfies CreateBookingResult;
```

| | Checks the shape | Keeps the specific inferred type |
|---|---|---|
| `const x: T = value` | Yes | No, `x` becomes `T` |
| `value as T` | Only loosely, and can hide mistakes | No, treated as `T` |
| `value satisfies T` | Yes | Yes |

**Interview Q:** *Why use `satisfies` instead of `as`?*

`as` tells the compiler to trust you and can hide mistakes. `satisfies` makes the compiler verify the value.

### 2. A generic filter function: `<T extends Shape>(items: T[]): T[]`

The home page search filters events. The function only needs a few fields, but it has to return the **same type** it was given, whether that's a full event from the database or a smaller card-sized object.

```ts
// lib/event-search.ts
import type { EventFields } from "@/database"; // type only: erased from the compiled JS

export type EventSearch = { q?: string; where?: string };

type SearchableEvent = Pick<EventFields, "title" | "location" | "mode" | "tags">;

export function filterEvents<T extends SearchableEvent>(events: T[], { q, where }: EventSearch): T[] {
  // ...returns events.filter(...)
}
```

Reading the signature piece by piece:

| Part | What it means |
|---|---|
| `<T ...>` | A type parameter. `T` is filled in at each call from the argument's type. |
| `extends SearchableEvent` | A constraint: `T` must have at least `title`, `location`, `mode` and `tags`. Extra fields are allowed. |
| `Pick<EventFields, ...>` | A utility type that builds a type from just those fields of `EventFields`. It only changes what TypeScript checks: real objects keep all their fields at runtime. |
| `import type` | Imports only a type. It's removed from the compiled JavaScript, so it can't pull server code (like the Mongoose model file) into the bundle. |
| `events: T[]` | An array of whatever type was passed in. |
| `{ q, where }: EventSearch` | Destructuring in the parameter list: the second argument is an object, and `q` and `where` come straight out of it. |
| `: T[]` | The return type. The caller gets back the same type it passed in. |

**Why not just `(events: SearchableEvent[]): SearchableEvent[]`?** That compiles, but the result would only know the four picked fields. The caller would lose `slug` and `date`, and `<EventCard {...event} />` would fail to type-check. With the generic, `filterEvents(cards, search)` returns the cards' own type, all fields included.

```ts
const cards: CardEvent[] = /* title, slug, date, time, mode, location, tags */;
const result = filterEvents(cards, { q: "react" }); // CardEvent[], slug and date still there
filterEvents([{ title: "x" }], {});                 // error: missing location, mode, tags
```

**Interview Q:** *What does `<T extends X>` do in a function signature?*

It declares a type parameter limited to types that have at least `X`'s shape. Inside the function you can use `X`'s fields safely, and the return type can still be the caller's exact type `T`. That's how a reusable helper keeps full type information.

**Interview Q:** *Generic vs. using the base type directly?*

With the base type, everything that comes out is widened to the base type and the extra fields are lost. With a generic, the input type flows through to the output.

### 3. Search filter logic: normalize input, OR inside a filter, AND between filters

The search form has two boxes, **what** and **where**. The body of `filterEvents` (#2) follows a pattern that fits most search and filter UIs.

**Step 1: normalize the input.** Users type `"  #React "`, but the data has `react`. Clean both sides the same way before comparing.

```ts
// lib/event-search.ts
const clean = (value?: string) => value?.trim().toLowerCase().replace(/^#/, "") ?? "";
```

| Piece | Does | Example |
|---|---|---|
| `value?.` | Optional chaining: if `value` is `undefined`, stop and return `undefined` instead of crashing | `clean(undefined)` doesn't throw |
| `.trim()` | Removes spaces at the start and end | `"  React "` → `"React"` |
| `.toLowerCase()` | Makes matching case-insensitive | `"React"` → `"react"` |
| `.replace(/^#/, "")` | Regex: `^` is "start of string", so only a **leading** `#` is removed | `"#ai"` → `"ai"`, `"c#"` stays `"c#"` |
| `?? ""` | Nullish coalescing: if the result is `undefined`, use `""` | `clean(undefined)` → `""` |

Always returning a string means the rest of the code never has to check for `undefined`. (`?.` and `??` are covered in more depth in [Talent Pipeline notes #10](./typescript-react-nextjs-from-Talent-Pipeline-Tracker.md#10-optional-chaining-and-nullish-coalescing).)

**Step 2: each filter is a boolean built with `||`, and the results are combined with `&&`.**

```ts
return events.filter((event) => {
  const matchesWhat =
    !what ||                                                     // empty box: everything matches
    event.title.toLowerCase().includes(what) ||                  // title contains it, OR
    (event.tags ?? []).some((tag) => tag.toLowerCase().includes(what)); // any tag contains it

  const matchesWhere =
    !place ||
    (place === "online"
      ? event.mode !== "in-person"                               // "online": check the format only (online or hybrid)
      : (event.location ?? "").toLowerCase().includes(place));   // anything else: check the city

  return matchesWhat && matchesWhere;                            // must pass BOTH boxes
});
```

- **`!what ||` first:** `""` is falsy, so an empty box makes the whole condition `true` and that filter is skipped. Without it, `"anything".includes("")` happens to be `true` anyway, but the guard states the intent and short-circuits the work.
- **`||` inside a filter:** different ways to match the same box. Any one is enough.
- **Ternary (`? :`) inside a filter:** when the input decides *which* check applies, choose one branch instead of OR-ing them together (see the bug below).
- **`&&` between filters:** each box narrows the results further. A React event in New York, searched with `what=react` and `where=online`, is **excluded**, because `matchesWhere` is false.
- **`.filter()`** returns a new array of the items whose callback returned `true`. The original array is never changed.
- **`.some()`** returns `true` as soon as one element passes, and stops checking there. Its partner `.every()` needs all elements to pass.
- **`?? []` and `?? ""`:** `tags` and `location` are optional, so they get a safe default before calling `.some()` or `.toLowerCase()`.

**A bug I found and fixed: `||` where a ternary was needed.** My first version OR-ed all three checks:

```ts
// Before: "online" could still fall through to the city check
!place ||
(place === "online" && event.mode !== "in-person") ||
(event.location ?? "").toLowerCase().includes(place);
```

With `where=online`, an **in-person** event in a city like "Onlineville, TX" failed the format check, then passed the city check, so it showed up as "online". The fix makes the two checks exclusive: `"online"` means check the format, anything else means check the city, never both. Free-text search often has edge cases like this, so it's worth asking "can a keyword accidentally match a different field?"

**Interview Q:** *When should a filter use a ternary instead of `||`?*

Use `||` when any of several checks may match the same input. Use a ternary when the input itself decides which single check applies, because `||` lets a value that fails the intended check slip through another one.

**Step 3: read the URL safely.** In Next.js, `searchParams.q` is typed `string | string[] | undefined`, because a URL can repeat a key: `?q=a&q=b`.

```ts
export const firstParam = (value: string | string[] | undefined) =>
  Array.isArray(value) ? value[0] : value; // string | undefined
```

`Array.isArray` is a type guard. In the `true` branch TypeScript knows `value` is `string[]`, and in the other branch it's `string | undefined`. That's type narrowing, also covered in [Talent Pipeline notes #4](./typescript-react-nextjs-from-Talent-Pipeline-Tracker.md#4-type-narrowing).

**Interview Q:** *How would you combine several optional search filters?*

Normalize each input, make each filter `!input || (ways it can match)`, then combine the filters with `&&`. An empty filter passes everything, so users can fill in any combination of boxes.

**Interview Q:** *`.some()` vs `.every()` vs `.filter()`?*

`.some()` returns a boolean: does at least one element pass? It stops at the first match. `.every()` returns a boolean: do all elements pass? It stops at the first failure. `.filter()` returns a new array of every element that passes.

**Interview Q:** *Why is `searchParams.q` typed `string | string[] | undefined`?*

A parameter can be missing, appear once, or repeat (`?tag=a&tag=b`). Code has to narrow it to the shape it expects before using it.

### 4. Upcoming events: compare date strings, sort with `localeCompare`

`getUpcomingEvents` does two things: it keeps only events happening today or later, then sorts them from earliest to latest. The whole function:

```ts
type DatedEvent = { date: string; time: string }; // "2026-11-07", "14:00"

export function getUpcomingEvents<T extends DatedEvent>(
  events: T[],
  today = new Date().toISOString().slice(0, 10)
): T[] {
  return events
    .filter((event) => event.date >= today)
    .sort((a, b) => `${a.date} ${a.time}`.localeCompare(`${b.date} ${b.time}`));
}
```

**Why `T`?** Same pattern as `filterEvents` in #2. `T` is a placeholder type filled in at each call. `extends DatedEvent` means it must have at least `date` and `time`. Pass in `TechEvent[]` and you get `TechEvent[]` back, so `upcoming[0].technology` still type-checks. With `(events: DatedEvent[]): DatedEvent[]` the result would only know `date` and `time`. The name `T` is just a convention (for "Type"); `<EventType extends DatedEvent>` means the same thing.

**The default `today` parameter.** If the caller doesn't pass `today`, it's computed when the function is called:

```ts
new Date()                    // now
  .toISOString()              // "2026-11-07T22:14:00.000Z"
  .slice(0, 10)               // "2026-11-07"  (first 10 characters: YYYY-MM-DD)
```

Having `today` as a parameter also makes the function easy to test: pass a fixed date instead of depending on the real clock.

**`.filter()` compares dates as strings.** `"2026-11-05" >= "2026-11-07"` is a plain string comparison, character by character. It works because `YYYY-MM-DD` is zero-padded and goes from largest unit to smallest, so alphabetical order is the same as date order. It would **not** work for `"7/11/2026"` or `"2026-11-7"`.

```ts
const today = "2026-11-07";
"2026-11-05" >= today // false: removed
"2026-11-07" >= today // true: kept (today counts as upcoming)
"2026-11-10" >= today // true: kept
```

**`.sort()` with `localeCompare`.** The comparator gets two events, `a` and `b`. A template literal joins date and time into one sortable string, and `localeCompare` returns a negative number (`a` first), `0` (same position) or a positive number (`b` first).

```ts
`${a.date} ${a.time}` // "2026-11-10 09:00"
`${b.date} ${b.time}` // "2026-11-07 14:00"
"2026-11-10 09:00".localeCompare("2026-11-07 14:00") // positive: b comes first
```

Joining date **and** time matters: two events on the same day are then ordered by time (`09:00` before `18:00`). Like the date, `HH:mm` must be zero-padded and 24-hour (`"9:00"` would sort after `"18:00"`).

**`.filter()` before `.sort()` protects the input.** `.sort()` changes the array it's called on. Here it runs on the **new** array that `.filter()` returned, so the caller's `events` array is never changed. Sorting `events` directly would reorder the caller's data. (`.toSorted()` is the newer non-mutating alternative.)

**Two limitations to know:**

- **`toISOString()` is UTC, not local time.** At 10 PM on Nov 7 in New York it's already Nov 8 in UTC, so the default `today` would be `"2026-11-08"` and today's evening events would disappear. A local date needs something like `new Date().toLocaleDateString("en-CA")`, which gives `YYYY-MM-DD` in the user's time zone.
- **It filters by date only.** An event at 9 AM today still shows at 6 PM today. That's fine if "upcoming" means "today or later". If it means "not started yet", compare the full `` `${date} ${time}` `` string against the current date and time.

**Interview Q:** *Why can you compare dates as strings here?*

Because they're ISO `YYYY-MM-DD`: fixed width, zero-padded, biggest unit first. For that format, string order equals chronological order. Any other format should be parsed into a `Date` (or a timestamp) first.

**Interview Q:** *What does a `.sort()` comparator return, and does `.sort()` mutate?*

Negative to put `a` first, positive to put `b` first, `0` to keep their order. `.sort()` mutates the array in place and also returns it, so sort a copy (`.filter()`, `[...arr]` or `.toSorted()`) when the input belongs to someone else.

**Interview Q:** *What's the risk with `new Date().toISOString().slice(0, 10)` as "today"?*

It's the UTC date. Near midnight it can be a day ahead of or behind the user's local date.

---

## Filters in the URL

### 5. Filter pills as links: `URLSearchParams`, `?mode=` and `aria-current`

`ModeFilter` shows four pills: **All**, **Online**, **In person**, **Hybrid**. The key idea: **the component doesn't filter anything.** Each pill is a `<Link>` to a URL with `?mode=` set. The page reads `searchParams` and runs `filterEvents` (#3). Because the choice lives in the URL, it survives a refresh, works with the back button, can be shared, and needs no `useState`, so the component can stay a Server Component. (The general idea is in [Talent Pipeline notes #39](./typescript-react-nextjs-from-Talent-Pipeline-Tracker.md#39-the-url-as-state).)

```
click "Online" → /?q=React&mode=online#events → page reads searchParams → filterEvents → online events shown
```

**The options list.** Each option has a required `label` and an optional `value`. **All** has no `value` on purpose: "All" means "no mode filter", not a fourth mode.

```tsx
const OPTIONS: { value?: EventMode; label: string }[] = [
  { label: "All" },                                         // no value = no ?mode=
  { value: "online", label: FORMAT_LABELS.online },
  { value: "in-person", label: FORMAT_LABELS["in-person"] }, // brackets: "in-person" has a hyphen
  { value: "hybrid", label: FORMAT_LABELS.hybrid },
];
```

`FORMAT_LABELS.in-person` would be read as `FORMAT_LABELS.in - person` (a subtraction), so a key with a hyphen needs bracket notation. Taking the labels from `FORMAT_LABELS` keeps the pill text the same as the badge on each event card.

**The props.** The component needs the current search (`q`, `where`) plus the current `mode`. `&` is an intersection type: it combines both types into one ([Talent Pipeline notes #9](./typescript-react-nextjs-from-Talent-Pipeline-Tracker.md#9-intersection-types-)).

```tsx
type ModeFilterProps = EventSearch & { mode?: EventMode };
// same as { q?: string; where?: string; mode?: "online" | "in-person" | "hybrid" }

const ModeFilter = ({ q, where, mode }: ModeFilterProps) => ( /* ... */ );
```

**Building each link with `URLSearchParams`.** For every option, start from an empty set of params and add only what has a value. This **keeps the other filters**: clicking a pill changes `mode` but keeps the user's `q` and `where`.

```tsx
const params = new URLSearchParams();
if (q) params.set("q", q);
if (where) params.set("where", where);
if (value) params.set("mode", value);   // "All" has no value, so ?mode= is dropped
const query = params.toString();        // "q=React&where=New+York&mode=online"
```

`URLSearchParams` also encodes values for you: the space in `New York` becomes `+`, and `&` or `#` inside a value can't break the URL. That's safer than building `"?q=" + q` by hand ([Talent Pipeline notes #17](./typescript-react-nextjs-from-Talent-Pipeline-Tracker.md#17-urlsearchparams-and-encodeuricomponent)).

**Which pill is selected.** Compare the option's value with the current mode:

```tsx
const selected = value === mode;
```

With no `?mode=` in the URL, `mode` is `undefined`, and **All**'s `value` is also `undefined`. `undefined === undefined` is `true`, so **All** is selected by default without any special case.

**The link itself.** A ternary inside the template literal adds `?` only when there are params, so the "All with no search" link is a clean `/#events` rather than `/?#events`.

```tsx
<Link
  key={label}                                       // stable, unique key for .map()
  href={`/${query ? `?${query}` : ""}#events`}      // "/?mode=online#events" or "/#events"
  scroll={false}                                    // don't jump to the top of the page
  aria-current={selected ? "true" : undefined}      // screen readers hear "current"
  className={`... rounded-full border px-4 ${
    selected ? "border-accent bg-accent text-on-accent" : "border-border text-text"
  }`}
>
  {label}
</Link>
```

| Piece | Why |
|---|---|
| `#events` | The fragment points at `<section id="events">`, so the user stays at the results list |
| `scroll={false}` | Stops Next.js from scrolling to the top after the navigation |
| `aria-current="true"` | Tells assistive tech which pill is active. `undefined` leaves the attribute out entirely. `"page"` is meant for links to the current page, so `"true"` fits a filter better |
| `key={label}` | React needs a stable key for items made by `.map()`; the labels are unique |
| conditional `className` | Shared classes for every pill, plus one of two color sets depending on `selected` |
| `<nav aria-label="...">` | Groups the pills as a named navigation region |

**Planned fix: validate `?mode=` on the page.** `EventMode` is only a TypeScript type, and types disappear at runtime. A user can type `?mode=banana` into the URL. The page should check the value before trusting it:

```ts
const MODES = ["online", "in-person", "hybrid"] as const;
const isEventMode = (value?: string): value is EventMode =>
  MODES.includes(value as EventMode);

const raw = firstParam(searchParams.mode);       // from #3
const mode = isEventMode(raw) ? raw : undefined; // anything unknown means "All"
```

**Interview Q:** *Why make filters links instead of buttons with `useState`?*

The URL becomes the single source of truth. Filters survive a refresh, the back button works, and the link can be shared. The server can read `searchParams` and filter before rendering, and the component needs no client JavaScript.

**Interview Q:** *Why build the query with `URLSearchParams` instead of string concatenation?*

It encodes special characters (spaces, `&`, `#`, `=`) correctly, and it's easy to add only the params that have values, so the other filters are kept.

**Interview Q:** *TypeScript says `mode` is `EventMode`. Why validate it?*

Types are checked at compile time only. URL input arrives at runtime and can be any string, so it must be checked (for example with a type guard) before use.

---

## Next.js rendering and config

### 6. `cacheComponents`: "Uncached data was accessed outside of `<Suspense>`"

This was a real production build failure, and it only appeared in `next build`.

```text
Error: Route "/events/[slug]": Uncached data was accessed outside of <Suspense>.
```

With `cacheComponents: true`, Next.js prerenders a static shell of each page. Anything only known at request time, such as a `fetch` or `await params`, must be cached with `"use cache"` or sit inside `<Suspense>`, so the shell can be sent first.

**Before: the failing code.** The whole page awaits request-time data.

```tsx
// app/events/[slug]/page.tsx
const EventDetailsPage = async ({ params }: EventPageProps) => {
  const { slug } = await params;
  const res = await fetch(`${BASE_URL}/api/events/${slug}`);
  // ...
};
```

**After: the fix.** The page is synchronous, and the data work moves inside the boundary.

1. The page is no longer `async`, so it waits for nothing and Next.js can send it immediately. `params` is passed along still unresolved, as a Promise.
2. `<Suspense>` sets the loading state, so visitors see "Loading event..." until the content is ready.
3. `EventDetailsContent` does the slow work: it reads the slug and fetches the event. When it finishes, its content replaces the loading message.

```tsx
const EventDetailsPage = ({ params }: EventPageProps) => (
  <Suspense fallback={<div>Loading event...</div>}>
    <EventDetailsContent params={params} /> {/* awaits params and fetches here */}
  </Suspense>
);
```

**Trade-off I found by testing:** a missing event now shows the 404 page, but the response status is 200. The status is sent with the static shell, before `notFound()` runs during streaming.

**Why it's worth having anyway:** without `Suspense`, visitors see nothing until all the data is ready. With it, the navbar and the fallback appear right away, and only the part inside the boundary waits. This applies in production too, because `next.config.ts` is used for both development and production, and the error stopped `npm run build`, so the site couldn't have been deployed.

**Interview Q:** *Why use `<Suspense>` in a Server Component page?*

To send the rest of the page immediately and stream the slow part in when it's ready. The `fallback` is what shows in the meantime, so one slow query doesn't hold up the whole page.

**Interview Q:** *What is Partial Prerendering?*

The page's static parts are prerendered and sent immediately, then dynamic parts stream in through `<Suspense>` boundaries. Users see content fast, even when some data is slow.

### 7. Server rendering: the home page events arrive in the HTML

**The main idea.** The home page lists events, but the browser's Network tab shows no API call for them. A Server Component queries MongoDB on the server, React renders the result to HTML, and that HTML is the response to the page request itself. The data never travels as a separate `fetch`.

**What I saw in DevTools.** With the filter on Fetch/XHR, the list was empty. On All or Doc, after a reload, one `document` request (`localhost`) appeared, and its Response was the full HTML with every event title already in it. Two details hide that request: it's only recorded if DevTools was open before the page loaded, and a `<Link>` navigation doesn't load a new document. It shows a `?_rsc=` fetch instead.

**The page.** It isn't `async`. It passes the `searchParams` Promise on, and the part that waits for data sits inside `<Suspense>` (the pattern from #6).

```tsx
// app/page.tsx
export default function Page({ searchParams }: { searchParams: Promise<HomeSearchParams> }) {
  const query = searchParams.then(parseHomeQuery);

  return (
    <Suspense fallback={<p>Loading events...</p>}>
      <NextUp query={query} />
    </Suspense>
  );
}
```

**The Server Component.** It's an `async` component with no `"use client"`, so it runs only on the server. It calls a data function directly, with no URL and no `fetch` ([API notes #7](../backend/nextjs-api-from-StackMeet.md#7-import-server-only-and-the-data-access-layer)). A failed query logs on the server and shows an empty list instead of breaking the page.

```tsx
// components/home/NextUp.tsx
const NextUp = async ({ query }: { query: Promise<HomeQuery> }) => {
  const { q, where, mode } = await query;
  const events = await getUpcomingEvents({ q, where, mode, limit: 9 }).catch((error): EventRecord[] => {
    console.error("Loading the home page events failed:", error);
    return [];
  });

  return events.map((event) => <EventCard key={event.slug} {...event} />);
};
```

**The data function.** It's a plain async function marked `server-only`, so it can't be imported into browser code by mistake.

```ts
// lib/data/events.ts
import "server-only";

export async function getUpcomingEvents(options: UpcomingEventsOptions = {}): Promise<EventRecord[]> {
  const { limit } = options;

  await connectDB();
  const query = Event.find(buildUpcomingFilter(options)).sort({ date: 1, time: 1 });
  if (limit) query.limit(limit);
  return (await query.lean<EventDoc[]>()).map(toRecord);
}
```

**What happens on a request to `/`:**

1. The browser asks for `/`.
2. On the server, `NextUp` awaits `getUpcomingEvents()`, which queries MongoDB.
3. React renders the components and data to HTML and streams it as the `document` response.
4. The browser shows that HTML right away, then downloads the JavaScript for the client components (the search box and the filters).
5. React **hydrates** the page: it attaches event handlers to the existing HTML so those parts become interactive. The `self.__next_f.push(...)` scripts at the end of the HTML carry the RSC payload React uses for this.

**Why it's built this way:**

- **Speed:** visitors see events without waiting for JavaScript and then an API round trip.
- **SEO:** crawlers read the event titles straight from the HTML.
- **Less JavaScript:** a Server Component sends no component code to the browser. Only `"use client"` components do.
- **Security:** the database connection string and queries never leave the server.

**Rendering approaches compared:**

| Approach | When the HTML is built | Example |
|---|---|---|
| CSR (client-side rendering) | In the browser, after JavaScript runs and fetches data | Classic React with `useEffect` + `fetch('/api/...')` |
| SSG (static generation) | Once, at build time | Docs or marketing pages |
| SSR (server-side rendering) | On the server, on every request | The home page's event list |
| PPR (Partial Prerendering) | A static shell at build time, with dynamic parts streamed per request | The home page with `cacheComponents: true` (#6) |

The event list has to render per request because it depends on `searchParams` (`?q=`, `?where=`, `?mode=`). With `cacheComponents` on, the parts outside `<Suspense>` can still go in the prerendered shell.

**Interview Q:** *Why don't you see an API call for the data on a server-rendered page?*

The data is fetched on the server while the page is rendering, so it arrives inside the HTML of the document response. The browser only makes data requests later, for example `?_rsc=` requests on client-side navigation or a Server Action call.

**Interview Q:** *What's the difference between SSR and React Server Components?*

SSR is about **when and where HTML is produced**: on the server, per request. Server Components are about **where a component runs**: only on the server, with no JavaScript shipped for it. Client components are server-rendered to HTML too, then hydrated in the browser. Server Components are never hydrated.

**Interview Q:** *What is hydration?*

The browser already has the HTML. React runs the client component code against it and attaches event handlers, so the page becomes interactive without being re-rendered from scratch.

### 8. Using `rewrites` as a reverse proxy for analytics

Requests go to my own domain and Next.js forwards them. Ad blockers often block known analytics domains, so a same-origin path makes the tracking more reliable.

- A **redirect** tells the browser to go to a new URL, and the address changes.
- A **rewrite** happens on the server, and the browser's URL stays the same.

**Forward the requests.** Anything sent to `/ingest` goes on to PostHog.

```ts
// next.config.ts
async rewrites() {
  return [
    { source: '/ingest/static/:path*', destination: 'https://us-assets.i.posthog.com/static/:path*' },
    { source: '/ingest/:path*', destination: 'https://us.i.posthog.com/:path*' },
  ];
},
skipTrailingSlashRedirect: true, // required for PostHog's trailing-slash API requests
```

**Point PostHog at my own path.** `api_host` sends its requests to `/ingest` instead of posthog.com.

```ts
// instrumentation-client.ts
posthog.init(process.env.NEXT_PUBLIC_POSTHOG_KEY!, {
  api_host: '/ingest', // same-origin path, not posthog.com
});
```

**Interview Q:** *What's the difference between a redirect and a rewrite?*

A redirect sends the browser to a new URL with a 3xx response. A rewrite serves the content from another location while keeping the original URL.

---

## React hooks

### 9. `useDropdownMenu`: click or tap outside, a close button, focus and arrow keys in a custom hook

The account menu's behavior lives in a [custom hook](./typescript-react-nextjs-from-Talent-Pipeline-Tracker.md#18-custom-hooks), and the component keeps only the markup. The hook file has no `"use client"` of its own, because it's only imported by a component that does.

**The state and the refs.** `isOpen` changes what's on screen, so it's state. The three refs only point at DOM elements, and the render output doesn't depend on them, so they don't need to trigger a re-render ([`useRef` vs `useState`](./typescript-react-nextjs-from-Talent-Pipeline-Tracker.md#22-useref-vs-usestate)).

```ts
// hooks/useDropdownMenu.ts
const [isOpen, setIsOpen] = useState(false);
const containerRef = useRef<HTMLSpanElement>(null); // wraps the button and the menu
const buttonRef = useRef<HTMLButtonElement>(null);  // gets focus back on Escape
const menuRef = useRef<HTMLDivElement>(null);       // used to find the menu items
```

**Listen only while the menu is open.** With `[isOpen]` as the dependency, the effect runs each time the menu opens or closes. The early return means a closed menu adds no listeners to the page.

```ts
useEffect(() => {
  if (!isOpen) return;
  // focus and listeners go here
}, [isOpen]);
```

**Moving focus when it opens.** Effects run after React has updated the DOM, so `menuRef.current` already points at the menu here. `querySelectorAll` returns a `NodeList`, which has no `.indexOf()`, so the spread makes it a real array. `items` is a function so each call reads the current items.

```ts
const items = () => [...(menuRef.current?.querySelectorAll<HTMLElement>('[role="menuitem"]') ?? [])];
items()[0]?.focus();
```

**Clicking or tapping outside.** `.contains()` is true when the clicked element is the container or anything inside it. The `as Node` is needed because `e.target` is typed as the broader `EventTarget`.

```ts
// pointerup, not pointerdown: on a touch screen, scrolling starts with a pointerdown
// outside the menu, but ends in pointercancel instead of pointerup, so a scroll
// leaves the menu open while a tap outside still closes it.
const handlePointerUp = (e: PointerEvent) => {
  if (!containerRef.current?.contains(e.target as Node)) setIsOpen(false);
};
```

**Why `pointerup` and not `pointerdown`.** The first version listened for `pointerdown`, and on a phone the menu closed as soon as the user scrolled the page. A finger touching the screen to scroll fires `pointerdown` outside the menu, the same as the start of a tap. What differs is the end:

| Gesture | Events fired | Menu with `pointerdown` | Menu with `pointerup` |
|---|---|---|---|
| Click with a mouse outside | `pointerdown` → `pointerup` → `click` | closes | closes |
| Tap outside on a phone | `pointerdown` → `pointerup` → `click` | closes | closes |
| Scroll on a phone | `pointerdown` → `pointercancel` (the browser takes over to scroll) | **closes** (the bug) | stays open |

Once the browser decides a touch is a scroll, it sends `pointercancel` and no `pointerup`. So listening for `pointerup` tells a tap apart from a scroll without measuring how far the finger moved. A `click` listener on `document` would also skip scrolls, but iOS Safari doesn't always fire `click` for taps on elements that aren't clickable, like plain text, so taps on the page would sometimes not close the menu.

The container wraps the **button as well as the menu**, and that matters. If only the menu counted as inside, pressing the open button would close the menu on `pointerup`, then the `click` that follows would toggle it open again, so it could never be closed that way.

**A close button inside the menu.** On a phone, "tap somewhere outside" isn't obvious, so the menu also has a ✕. It closes the menu and moves focus back to the button that opened it, the same as Escape, so a keyboard or screen reader user doesn't lose their place when the focused ✕ disappears. The hook provides it as `dismiss`, and the component only renders the button:

```tsx
// components/layout/AccountMenu.tsx
<button type="button" onClick={dismiss} aria-label="Close menu" className="size-11 ...">
  <svg aria-hidden="true" ...><path d="M6 6l12 12M18 6L6 18" /></svg>
</button>
```

The button is 44×44 px, the usual minimum touch target, and `aria-label` names it, because the icon alone has no text.

**Escape.** The menu closes and focus goes back to the button. Otherwise the focused item is removed from the page and a keyboard user loses their place.

```ts
if (e.key === "Escape") {
  setIsOpen(false);
  buttonRef.current?.focus();
}
```

**Arrow keys that wrap around.** `preventDefault` stops the page from scrolling. The last line finds the next position and wraps at both ends.

```ts
if (e.key === "ArrowDown" || e.key === "ArrowUp") {
  e.preventDefault();
  const all = items();
  const step = e.key === "ArrowDown" ? 1 : -1;
  const current = all.indexOf(document.activeElement as HTMLElement);
  all[(current + step + all.length) % all.length]?.focus();
}
```

Adding `all.length` matters because JavaScript's `%` keeps the sign of the left side, so `-1 % 3` is `-1`, not `2`. With 3 items:

| Focus is on | Key | Calculation | Moves to |
|---|---|---|---|
| Index 2 (last) | ArrowDown | `(2 + 1 + 3) % 3` | 0 (first) |
| Index 0 (first) | ArrowUp | `(0 - 1 + 3) % 3` | 2 (last) |

**Known edge case:** if focus isn't on an item, `indexOf` returns `-1`. ArrowDown still lands on the first item, but ArrowUp gives `(-1 - 1 + 3) % 3 = 1`, the second-to-last item rather than the last.

**Registering and removing the listeners.** The cleanup runs when the menu closes and when the component unmounts ([effect cleanup](./typescript-react-nextjs-from-Talent-Pipeline-Tracker.md#20-useeffect-cleanup-and-dependency-arrays)). `removeEventListener` only works when given the same function that was added, which is why the handlers are named variables instead of inline arrow functions.

```ts
document.addEventListener("pointerup", handlePointerUp);
document.addEventListener("keydown", handleKeyDown);
return () => {
  document.removeEventListener("pointerup", handlePointerUp);
  document.removeEventListener("keydown", handleKeyDown);
};
```

**What the hook hands back.** The component gets values and actions, and never touches `setIsOpen`. `toggle` uses a [functional update](./typescript-react-nextjs-from-Talent-Pipeline-Tracker.md#19-usestate-and-functional-updates) so it always flips the latest value. `close` is for the menu links, which navigate away, so focus doesn't need to go anywhere. `dismiss` is for the ✕, which stays on the page, so focus goes back to the button.

```ts
return {
  isOpen,
  toggle: () => setIsOpen((open) => !open),
  close: () => setIsOpen(false),
  // For a close button inside the menu: like Escape, focus goes back to the menu's button.
  dismiss: () => {
    setIsOpen(false);
    buttonRef.current?.focus();
  },
  containerRef,
  buttonRef,
  menuRef,
};
```

**Interview Q:** *How do you detect a click outside an element in React?*

Put a ref on the element, listen on `document`, and check `ref.current.contains(e.target)`. Add the listener in an effect and remove it in the cleanup. Listen for `pointerup` rather than `pointerdown`, so scrolling on a touch screen doesn't count as a click outside.

**Interview Q:** *Why might a dropdown close when the user scrolls on a phone, and how do you fix it?*

If it closes on `pointerdown` outside, the touch that starts a scroll triggers it, because a scroll and a tap begin with the same `pointerdown`. They differ at the end: a tap fires `pointerup`, and a scroll fires `pointercancel` once the browser takes over. Closing on `pointerup` keeps the menu open during a scroll and still closes it on a tap.

**Interview Q:** *Why store a DOM element in `useRef` instead of `useState`?*

Changing a ref doesn't cause a re-render, and the element is only needed to call methods like `.focus()`. Keeping it in state would add renders for no visible change.

**Interview Q:** *Why can you call `.focus()` on the menu inside `useEffect`?*

The effect runs after React has committed the update to the DOM, so the menu exists and the ref is attached. During render it wouldn't exist yet.

**Interview Q:** *Why doesn't `removeEventListener(() => ...)` work with a new arrow function?*

It matches by function reference. A new arrow function is a different object, so nothing gets removed and the original listener stays active.

**Interview Q:** *How do you wrap an index in both directions?*

Use `(index + step + length) % length`. Adding `length` first keeps the value positive, because `%` in JavaScript can return a negative number.

**Interview Q:** *What keyboard behavior does an accessible dropdown menu need?*

Focus moves into the menu when it opens, arrow keys move between items, and Escape closes it and returns focus to the button that opened it. A close button inside the menu should return focus the same way. `aria-expanded` and `aria-haspopup` tell screen readers its state.

---

## React components

### 10. `AuthPanel`: one form for two tabs, a typed input wrapper, and an auth check first

Sign in and Create account are one form. The component only renders: the tab state and submit logic come from `useAuthForm` ([auth notes #7](../auth/auth-from-StackMeet.md)).

**One piece of state drives the screen.** Only `mode` is stored. `isSignUp` and `copy` are worked out from it on each render, so they can't get out of sync ([derived values](./typescript-react-nextjs-from-Talent-Pipeline-Tracker.md#24-derived-values-instead-of-state)).

```tsx
// components/auth/AuthPanel.tsx
const { mode, setMode, isSubmitting, handleSubmit } = useAuthForm(initialMode);
const isSignUp = mode === "sign-up";
const copy = COPY[mode];
```

**A lookup object instead of many ternaries.** Each tab's text sits together, and the JSX just reads `copy.heading`. If `COPY` were missing a key that `AuthMode` allows, `COPY[mode]` would be a compile error.

```tsx
const COPY = {
  "sign-in": { heading: "Welcome back", cta: "Sign in", switchLink: "Create one" },
  "sign-up": { heading: "Create your account", cta: "Create account", switchLink: "Sign in" },
};
```

**Rendering the tabs from an array.** The type on `TABS` means each `mode` must be a valid `AuthMode`. `aria-selected` tells screen readers which tab is active, because color alone doesn't.

```tsx
const TABS: { mode: AuthMode; label: string }[] = [
  { mode: "sign-in", label: "Sign in" },
  { mode: "sign-up", label: "Create account" },
];

{TABS.map((tab) => (
  <button key={tab.mode} type="button" role="tab" aria-selected={tab.mode === mode} onClick={() => setMode(tab.mode)}>
    {tab.label}
  </button>
))}
```

`type="button"` matters for any button inside a form, because a button with no type defaults to `submit`. These tabs are outside the form, so here it's just a safe habit. **Known limitation:** a full ARIA tabs pattern also has `role="tabpanel"` and arrow-key navigation between tabs. This follows the design's markup, which only has the roles above.

**Why typed text survives switching tabs.** The name field is added and removed, but the email input keeps what the user typed. React matches elements by their position among siblings. When the condition is false, `false` still fills that position, so the email field stays in the same slot and React reuses the same DOM input.

```tsx
<form onSubmit={handleSubmit} noValidate>
  {isSignUp && <AuthField id="auth-name" name="name" label="name" type="text" required />}
  <AuthField id="auth-email" name="email" label="email" type="email" required />
</form>
```

`noValidate` turns off the browser's own error bubbles. The server still validates everything.

**One password input, two meanings.** The `autoComplete` value tells password managers whether to fill a saved password or suggest a new one.

```tsx
autoComplete={isSignUp ? "new-password" : "current-password"}
```

**A typed wrapper around `<input>`.** `ComponentProps<"input">` gives the wrapper every real input prop, such as `type`, `name` and `placeholder`, without listing them. The intersection adds `label` and `hint`, and makes `id` required so the label can always connect to its input. The rest pattern takes out what the wrapper uses, and the spread passes everything else on.

```tsx
// components/auth/AuthField.tsx
type AuthFieldProps = ComponentProps<"input"> & {
  id: string;
  label: string;
  hint?: string;
};

const AuthField = ({ id, label, hint, ...inputProps }: AuthFieldProps) => (
  <div>
    <label htmlFor={id}>{label}</label>
    <input id={id} className="..." {...inputProps} />
    {hint && <span>{hint}</span>}
  </div>
);
```

Order matters with a spread: later props win. Because `{...inputProps}` comes after `className`, a caller's `className` would replace the wrapper's styles entirely.

**Checking auth before the panel renders.** My first version put the auth check beside the panel, so a signed-in user could briefly see the form before being redirected. Putting the check at the top of the page fixed that but failed `npm run build`, because `auth()` reads cookies and `cacheComponents` requires that to be inside `<Suspense>` (see #6). The working version puts the check and the panel in one async component, inside the boundary.

```tsx
// app/auth/sign-in/page.tsx
async function SignInContent({ searchParams }: SignInPageProps) {
  const session = await auth();
  if (session?.user) redirect("/");
  const initialMode = parseAuthMode(await searchParams);
  return <AuthPanel key={initialMode} initialMode={initialMode} />;
}

export default function SignInPage({ searchParams }: SignInPageProps) {
  return (
    <div data-full-width className="...">
      <Suspense fallback={null}>
        <SignInContent searchParams={searchParams} />
      </Suspense>
    </div>
  );
}
```

The type check and lint both passed on the broken version. Only the build prerenders pages, so only the build can catch it.

**Keeping an old URL working.** Creating an account used to be its own page. Now `/auth/sign-up` only redirects, so old links still work. `redirect()` from a Server Component sends a 307 temporary redirect, and because this page reads nothing per visitor, it's built as a static route.

```tsx
// app/auth/sign-up/page.tsx
export default function SignUpPage() {
  redirect("/auth/sign-in?tab=create");
}
```

**Opening a tab from the URL.** The parsing is a plain function in `lib/`, not in the page. `searchParams` values are whatever someone typed, so only the exact value `create` opens that tab, and anything else falls back to Sign in. `firstParam` handles a repeated `?tab=a&tab=b` (#3).

```ts
// lib/auth-query.ts
export const parseAuthMode = (params: AuthSearchParams): AuthMode =>
  firstParam(params.tab) === "create" ? "sign-up" : "sign-in";
```

The hook uses that value as the starting state.

```ts
// hooks/useAuthForm.ts
export function useAuthForm(initialMode: AuthMode = "sign-in") {
  const [mode, setMode] = useState<AuthMode>(initialMode);
```

**The URL sets the first tab only.** After that, clicking a tab calls `setMode` and the URL stays the same. That's a deliberate difference from the [URL as state](./typescript-react-nextjs-from-Talent-Pipeline-Tracker.md#39-the-url-as-state) pattern used by the home filters, where the URL is the single source of truth. Which tab is showing doesn't need to survive a refresh or be shared, so plain state is enough.

**Why the component needs a `key`.** `useState` reads its starting value only the first time a component mounts. Going from `?tab=create` to `/auth/sign-in` through the navbar changes the prop, but React keeps the same component and its old state, so the Create account tab would stay open. A different `key` tells React it's a new component, so the state starts over.

```tsx
<AuthPanel key={initialMode} initialMode={initialMode} />
```

**Interview Q:** *Why does `{condition && <Field />}` keep the next input's value when it toggles?*

React matches children by position. `false` holds that position, so the following element doesn't move and React keeps its DOM node and state.

**Interview Q:** *How would you force an input to reset when something changes?*

Give it a different `key`. A new key tells React it's a different element, so it creates a fresh one.

**Interview Q:** *How do you type a component that wraps a native element?*

Use `ComponentProps<"input">`, add your own props with `&`, and pass the rest through with a spread.

**Interview Q:** *Does the order of `className` and `{...props}` matter?*

Yes. Later props override earlier ones, so the spread's position decides whether the caller can replace a value.

**Interview Q:** *Why isn't `aria-selected` just decoration?*

It exposes the state to assistive technology. Without it, a screen reader user can't tell which tab is active from a color change.

**Interview Q:** *How do you stop signed-in users from seeing a sign-in form?*

Check the session on the server before rendering the form, and redirect if there is one. With `cacheComponents`, that check has to be inside `<Suspense>`.

**Interview Q:** *Why doesn't `useState(prop)` update when the prop changes?*

The argument is only used on the first render. Later renders ignore it. To restart the state when the prop changes, give the component a `key` based on that prop.

**Interview Q:** *When should UI state live in the URL instead of `useState`?*

Use the URL when it should survive a refresh, work with the back button, or be shareable, like search filters. Use `useState` for short-lived details like which tab of a form is open.

**Interview Q:** *Why validate a value read from `searchParams`?*

It comes from the URL, so it can be anything, and TypeScript types don't exist at runtime. Check it against the values you allow and fall back to a default.

**Interview Q:** *How do you retire a page without breaking old links?*

Keep the route and redirect it to the new location. Use a temporary redirect (307) if it may change, or a permanent one (308) when it won't.

---

## Forms

### 11. Create event: a multi-step form with React Hook Form and Zod

**The main idea.** Creating an event is one form shown in three steps. React Hook Form holds every value in one place, a separate Zod schema checks each step, and the last step sends everything to the server as `FormData`. The component only renders. The behavior lives in a [custom hook](./typescript-react-nextjs-from-Talent-Pipeline-Tracker.md#18-custom-hooks), and the rules live in a plain file in `lib/`.

```text
proxy.ts checks the session
  → step 1 → Continue validates step 1
  → step 2 → Continue validates step 2
  → step 3 → Publish validates step 3
  → FormData → POST /api/events
  → sign-in check → event limit check → image upload → save to MongoDB
  → success toast, form resets
```

The sign-in check is covered in [auth notes #8](../auth/auth-from-StackMeet.md), and the image upload in [API notes #3](../backend/nextjs-api-from-StackMeet.md).

**Who does what.** The hook connects five separate tools, and each has one job.

| Part | Job |
|---|---|
| React state (`step`, `isSubmitting`) | What's on screen and whether it's busy |
| A ref (`reachedLastStepAt`) | A value to remember that the screen doesn't show |
| React Hook Form | Holds the values and runs validation |
| Zod | Defines the rules |
| `fetch` and `react-hot-toast` | Send the event and report the result |

**One schema per step.** The array index matches the step, so the resolver always uses the schema for the step on screen. Zod only checks the fields in that schema, which means Continue can't fail because of a field the user hasn't reached.

```ts
// lib/event-form.ts
export const STEP_SCHEMAS = [basicsSchema, whenWhereSchema, audienceSchema];

// hooks/useCreateEventForm.ts
const [step, setStep] = useState(1);

const form = useForm<EventFormValues>({
  resolver: zodResolver(STEP_SCHEMAS[step - 1]) as unknown as Resolver<EventFormValues>,
  defaultValues: EVENT_FORM_DEFAULTS,
});
```

The `as unknown as` cast is needed because each schema describes only part of `EventFormValues`. It turns off the compiler's check at that one line, so the schemas and the type have to be kept in step by hand.

**Continue validates, then moves.** `trigger` runs the validation without submitting. It returns `true` or `false`, and `shouldFocus` moves the cursor to the first invalid field. It has to be awaited, because validation is asynchronous.

```ts
const goNext = async () => {
  const stepIsValid = await form.trigger(undefined, { shouldFocus: true });
  if (!stepIsValid) return;
  if (step + 1 === TOTAL_STEPS) reachedLastStepAt.current = Date.now();
  setStep((current) => current + 1);
};
```

**Hidden steps stay mounted.** Every step is always rendered, and the inactive ones are hidden with the `hidden` attribute. The important case is the cover image: the browser keeps a file input's selection in the DOM element, and JavaScript can't put a file back into one. If the step unmounted, the chosen image would be lost.

```tsx
// components/createEvent/StepFields.tsx
<fieldset hidden={!active} className="...">{children}</fieldset>

// components/createEvent/CreateEventForm.tsx
<BasicsStep form={form} active={step === 1} />
<WhenWhereStep form={form} active={step === 2} />
<AudienceStep form={form} active={step === 3} />
```

**Hiding a step or removing it.** Both approaches show only one step, but they treat what's hidden differently.

| | `hidden={!active}` | `{active && <fieldset>...</fieldset>}` |
|---|---|---|
| Component stays mounted | Yes | No, it unmounts |
| HTML stays on the page | Yes, but isn't displayed | No, it's removed |
| Local React state | Kept | Reset when it comes back |
| A file input's selection | Kept | Lost |
| Cost | Every step renders from the start | Only the active step renders |

React Hook Form's values would survive either way, because the library holds them outside the inputs (see `shouldUnregister` in #11). Staying mounted is what protects the state that lives in the DOM or in the component.

**A wrapper that takes `children`.** `StepFields` is the shared box around each step. It handles the box and whether it's visible, and knows nothing about the fields inside, the validation or the request. Each step passes its fields between the tags, and they arrive as the `children` prop. `ReactNode` is the type for anything React can render.

```tsx
// components/createEvent/StepFields.tsx
import type { ReactNode } from "react";

const StepFields = ({ active, children }: { active: boolean; children: ReactNode }) => (
  <fieldset hidden={!active} className="flex flex-col gap-5 rounded-2xl border border-line bg-surface p-7">
    {children}
  </fieldset>
);
```

**CSS can undo `hidden`.** The browser's rule for `hidden` is just a low-priority `display: none`, so a class that sets `display`, like Tailwind's `flex`, would normally win and the step would stay visible. It works here because Tailwind 4's base styles set `[hidden]` to `display: none !important`. Without that rule, the class would have to be removed or overridden on hidden steps.

**The component decides what's on screen, the hook decides what happens.** `CreateEventForm` calls the hook and renders the result, so it only knows the current step, whether it's publishing, and which handlers to attach. All three steps get the same `form` object, because they're one form with one set of values.

```tsx
// components/createEvent/CreateEventForm.tsx
const { form, step, isSubmitting, goBack, handleSubmit, handleChange, handleKeyDown } = useCreateEventForm();

<form onSubmit={handleSubmit} onChange={handleChange} onKeyDown={handleKeyDown} noValidate>
```

**One submit handler for Continue and Publish.** Both buttons are `type="submit"`, so a click and the Enter key take the same path, and the buttons hold no logic. The handler looks at the step to choose what to do. Only the last step goes through React Hook Form's `handleSubmit`, which validates and then calls `publish`.

```tsx
// components/createEvent/CreateEventForm.tsx
{step > 1 && <Button variant="secondary" onClick={goBack} disabled={isSubmitting}>← Back</Button>}
{step < TOTAL_STEPS ? (
  <Button type="submit">Continue →</Button>
) : (
  <Button type="submit" disabled={isSubmitting}>{isSubmitting ? "Publishing..." : "Publish event"}</Button>
)}
```

```ts
// hooks/useCreateEventForm.ts
const handleSubmit = (e: React.SyntheticEvent<HTMLFormElement>) => {
  if (step < TOTAL_STEPS) {
    e.preventDefault();              // stop the browser's page-reloading submit
    goNext();
    return;
  }
  form.handleSubmit(publish)(e);
};
```

Back doesn't set a type because the shared `Button` defaults to `"button"`. A plain `<button>` inside a form would default to `submit`, and Back would then trigger Continue's validation as well.

```tsx
// components/ui/Button.tsx
const Button = ({ variant, size, className, type = "button", ...props }: ButtonProps) => (
  <button type={type} className={buttonClasses({ variant, size, className })} {...props} />
);
```

**Publish only checks step 3, and that's enough.** The only way to reach step 3 is to pass Continue on steps 1 and 2. To edit an earlier step the user has to go Back, and getting forward again runs that step's validation again.

**One change handler on the form.** A change inside any input bubbles up to the `<form>`, so one handler can clear the error for whichever field was edited, using the input's `name`. Handling events on a shared parent is called event delegation. This handler runs alongside the `onChange` that `register` puts on each input, and doesn't replace it.

```ts
const handleChange = (e: React.ChangeEvent<HTMLFormElement>) => {
  const name = e.target.name as Path<EventFormValues> | "";
  if (name) form.clearErrors(name);
};
```

**Enter can't publish.** Pressing Enter in a text input submits the form. That's useful for moving through the early steps, but on the last step it could publish by accident, so `keydown` cancels it there.

```ts
const handleKeyDown = (e: React.KeyboardEvent<HTMLFormElement>) => {
  if (e.key === "Enter" && step === TOTAL_STEPS && e.target instanceof HTMLInputElement) e.preventDefault();
};
```

**A double-click can't publish either.** Publish appears exactly where Continue was, so the second click of a double-click on Continue would land on Publish. The hook records when the last step was reached and ignores a submit in the next 500 ms. The time is in a [ref](./typescript-react-nextjs-from-Talent-Pipeline-Tracker.md#22-useref-vs-usestate) because only the handler reads it, and nothing on screen depends on it.

```ts
const reachedLastStepAt = useRef(0);

// in goNext, after the step passes validation
if (step + 1 === TOTAL_STEPS) reachedLastStepAt.current = Date.now();

// in handleSubmit, before publishing
if (Date.now() - reachedLastStepAt.current < PUBLISH_GUARD_MS) {
  e.preventDefault();
  return;
}
```

`Date.now()` doesn't create a timer or delay anything. It returns the current time in milliseconds, and the code compares two of those values.

| Action | Time since reaching step 3 | Result |
|---|---|---|
| Click Continue on step 2 | 0 ms | Step 3 opens and the time is saved |
| Accidental second click | 150 ms | Ignored |
| Deliberate click on Publish | 1000 ms | Publishes |

This only covers the double-click on arrival. Repeat clicks on Publish after that are stopped by disabling the button, and the unique `slug` in the database is the last line of defense.

**Three form methods with different jobs.**

| Method | What it does | Used for |
|---|---|---|
| `form.trigger()` | Validates and returns a boolean, without submitting | Continue |
| `form.handleSubmit(fn)` | Validates, then calls `fn` if it passed | Publish |
| `form.getValues()` | Reads the current values, without validating | Building the request |

**`handleSubmit(publish)(e)` is two calls.** `form.handleSubmit(publish)` doesn't validate anything yet. It returns a new event handler, and the `(e)` calls that handler straight away. It's usually written as `onSubmit={form.handleSubmit(publish)}`, but here the handler first has to decide between Continue and Publish.

```ts
const validatedSubmit = form.handleSubmit(publish);   // returns a function
validatedSubmit(e);                                   // validates, then calls publish
```

**Going back keeps the values.** `goBack` clears the errors on screen and changes the step, but doesn't touch the form values, so what the user typed is still there. `clearErrors` only removes the messages, and an invalid value stays invalid until it passes validation.

```ts
const goBack = () => {
  form.clearErrors();
  setStep((current) => current - 1);
};
```

**Typing the field name.** `Path<EventFormValues>` is a React Hook Form type covering every valid field name, including nested ones like `agenda.0.time`. `e.target.name` is only a `string`, so the `as` tells TypeScript to treat it as a valid path. Nothing checks that at runtime. The `""` is there because some controls have no name, which is what the `if` handles.

```ts
const name = e.target.name as Path<EventFormValues> | "";
if (name) form.clearErrors(name);
```

**Rules that depend on another field.** `superRefine` sees the whole object, so one field can decide whether another is required. `path` puts the error on the field that needs fixing.

```ts
const whenWhereSchema = z
  .object({ mode: z.enum(["online", "in-person", "hybrid"]), venue: z.string(), location: z.string() /* ... */ })
  .superRefine(({ mode, venue, location }, ctx) => {
    if (mode === "online") return;
    if (!venue.trim()) ctx.addIssue({ code: "custom", path: ["venue"], message: "Add a venue to continue." });
    if (!location.trim()) ctx.addIssue({ code: "custom", path: ["location"], message: "Add a city to continue." });
  });
```

The agenda uses the same tool for a "both or neither" rule. A row is fine when both boxes are filled or both are empty, so comparing the two booleans covers both cases.

```ts
if (Boolean(time.trim()) === Boolean(item.trim())) return;
ctx.addIssue({ code: "custom", path: [time.trim() ? "item" : "time"], message: "Add both a time and an item." });
```

| `time` | `item` | Comparison | Result |
|---|---|---|---|
| Empty | Empty | `false === false` | Valid, an unused row |
| Filled | Filled | `true === true` | Valid, a complete row |
| Filled | Empty | `true === false` | Error on `item` |
| Empty | Filled | `false === true` | Error on `time` |

**`register` for native inputs, `useController` for custom ones.** `register` connects a real `<input>` by spreading its `name`, `ref`, `onChange` and `onBlur`. The tags box isn't a single input holding a single value: the user types a draft and the form stores an array, so the component takes `field.value` and `field.onChange` and manages the input itself.

```tsx
<Input id="event-title" label="Title" error={errors.title?.message} {...form.register("title")} />

// components/createEvent/TagsInput.tsx
const { field } = useController({ control, name: "tags" });
if (tag && !field.value.includes(tag)) field.onChange([...field.value, tag]);
```

**The tags box holds two kinds of state.** The text being typed is `draft`, kept in `useState`, because it isn't form data until it becomes a tag. The finished tags are an array in React Hook Form. `useController` connects the two sides: `field.value` reads the array and `field.onChange` writes a new one.

```tsx
// components/createEvent/TagsInput.tsx
// "  ###React " becomes "react". /^#+/ means one or more # at the start.
const cleanTag = (value: string) => value.trim().toLowerCase().replace(/^#+/, "");

const { field } = useController({ control, name: "tags" });
const [draft, setDraft] = useState("");

const addDraft = () => {
  const tag = cleanTag(draft);
  if (tag && !field.value.includes(tag)) field.onChange([...field.value, tag]);
  setDraft("");
};

const handleKeyDown = (e: React.KeyboardEvent<HTMLInputElement>) => {
  if (e.key === "Enter") {
    e.preventDefault();
    addDraft();
  }
  if (e.key === "Backspace" && !draft) field.onChange(field.value.slice(0, -1));
};
```

| The user | What happens |
|---|---|
| Presses Enter | `preventDefault` stops the form submitting, and the draft becomes a tag |
| Presses Backspace in an empty box | `slice(0, -1)` removes the last tag |
| Leaves the box | `onBlur={addDraft}` keeps a tag that was typed but never confirmed |

`field` also has `onBlur` and `ref`, and this component uses neither. Without `field.onBlur` the field is never marked as touched, and without `field.ref` the library can't focus it on an error. Neither matters here, because nothing reads the touched state and a user can't make `z.array(z.string())` fail.

**Publishing reads `getValues`.** `handleSubmit` validates first and only then calls `publish`. The values it would pass in come from the resolver, and a Zod object drops keys it doesn't know, so they'd contain step 3's fields only. `getValues` returns the whole form.

```ts
const res = await fetch("/api/events", { method: "POST", body: toEventFormData(form.getValues()) });
```

**Building `FormData`.** `FormData` can carry a file, which JSON can't do without encoding it. Its values are only strings or files, so arrays are sent as JSON text and parsed on the server. No `Content-Type` header is set on purpose: the browser adds `multipart/form-data` with the boundary that separates the parts, and setting it by hand would leave the boundary out.

```ts
// lib/event-form.ts
const data = new FormData();
data.append("title", values.title.trim());
data.append("tags", JSON.stringify(values.tags));

const image = values.image?.[0];   // a file input's value is a FileList
if (image) data.append("image", image);
```

**The form can't get stuck.** `finally` runs on success, on an error response and on a thrown error, so the button and navbar always unlock. Reusing `toastId` turns the loading toast into the result instead of stacking a second one.

```ts
setIsSubmitting(true);
const toastId = toast.loading("Creating event...");

try {
  const res = await fetch(/* ... */);
  const data = await res.json();
  if (!res.ok) {
    toast.error(data.message || "Failed to create event.", { id: toastId });
    return;                          // finally still runs
  }
  toast.success(data.message, { id: toastId });
  form.reset(EVENT_FORM_DEFAULTS);
} finally {
  setIsSubmitting(false);
}
```

**A failed response isn't a thrown error.** `fetch` only rejects when the request itself fails, such as a network error. A 400 or 500 still resolves normally, so the code has to check `res.ok`, which is true for statuses 200 to 299. `catch` handles what's actually thrown: a network failure, or `res.json()` failing because the response wasn't JSON.

```ts
const res = await fetch("/api/events", { method: "POST", body: toEventFormData(form.getValues()) });
const data = await res.json();

if (!res.ok) {
  toast.error(data.message || "Failed to create event.", { id: toastId });
  return;
}
```

**Client checks don't replace server checks.** Zod runs in the browser to give fast, friendly errors, but anyone can call `POST /api/events` directly. The Mongoose model enforces the rules again when the event is saved. The route also runs its cheap checks first, sign-in and then the event limit, so a rejected request never reaches the image upload.

**Known gap.** The image uploads before the event is saved. If the save fails, for example because the title is already used, the image stays in Cloudinary with nothing pointing to it. A fix is to delete the upload in the `catch` block when the save fails.

**Interview Q:** *How do you validate only the current step of a multi-step form?*

Keep one schema per step and give the resolver the schema for the current step. Call `trigger()` on Continue and move on only if it returns `true`.

**Interview Q:** *Why keep hidden steps mounted instead of rendering only the current one?*

Inputs keep their DOM state, including a chosen file, which JavaScript can't restore into a file input. The cost is that every step renders from the start.

**Interview Q:** *What's the difference between `hidden={!active}` and `{active && <Step />}`?*

`hidden` keeps the component mounted and its HTML on the page, so local state and a chosen file are kept. `&&` unmounts the component, so its local state resets and its DOM is destroyed. The trade-off is that `hidden` renders every step from the start.

**Interview Q:** *What's the difference between `ReactNode` and `ReactElement`?*

`ReactNode` is anything React can render: elements, strings, numbers, arrays, fragments, `null` and more, so it's the usual type for `children`. `ReactElement` is only an element created from JSX, so a plain string wouldn't be allowed.

**Interview Q:** *What is the `children` prop, and why use it?*

It's whatever is placed between a component's opening and closing tags. It lets a wrapper handle layout without knowing its content, which is composition: one `StepFields` works for all three steps.

**Interview Q:** *You set `hidden` on an element but it's still visible. Why?*

`hidden` is a low-priority `display: none`, so any CSS that sets `display`, such as `display: flex`, overrides it. Add a rule like `[hidden] { display: none !important; }`, or don't apply the `display` class while it's hidden.

**Interview Q:** *Why use `<fieldset>` instead of a `<div>`?*

It's the semantic element for a group of related form controls, and a `<legend>` gives the group a name for screen readers. `<fieldset disabled>` also disables every control inside at once.

**Interview Q:** *Are fields inside a `hidden` fieldset still submitted?*

Yes, in a native form submission. `hidden` only affects display. Controls inside a `<fieldset disabled>` are the ones left out.

**Interview Q:** *Does hiding a step stop its fields from being validated?*

No. `hidden` only affects what's displayed. Validation depends on what the schema contains, so with one schema for the whole form, empty fields on later steps would block Continue. A schema per step avoids that.

**Interview Q:** *When `setStep(3)` runs, does React create a new form? What happens to the values already entered?*

React calls the component function again for the same instance, so it isn't a new form and its state and refs are kept. The values survive because React Hook Form holds them outside the render, and the inputs stay in the DOM because the steps stay mounted. Only the `active` props and the buttons change.

**Interview Q:** *Does `"use client"` mean a component only renders in the browser?*

No. It marks where the client bundle starts. Next.js still renders the component's initial HTML on the server, and the browser then hydrates it to attach the event handlers.

**Interview Q:** *What's the difference between `onClick={goBack}` and `onClick={goBack()}`?*

The first passes the function for React to call on click. The second calls it during render and passes its return value, so it runs at the wrong time.

**Interview Q:** *What is event delegation, and why does it work on a form?*

It means handling events on a shared parent instead of on each child. It works because events bubble up from the element where they happened, and `e.target` says which child that was.

**Interview Q:** *How do you make a grid row responsive without media queries, and what's `auto-fit` vs `auto-fill`?*

`repeat(auto-fit, minmax(200px, 1fr))` fits as many columns of at least 200px as the container allows, and wraps the rest. It responds to the container's width, not the screen's. `auto-fit` collapses empty columns so the items stretch to fill the row, while `auto-fill` keeps the empty columns and leaves that space blank.

```ts
// components/createEvent/WhenWhereStep.tsx
const ROW_CLASSES = "grid grid-cols-[repeat(auto-fit,minmax(200px,1fr))] gap-4";
```

**Interview Q:** *Why is React Hook Form fast compared to keeping each field in `useState`?*

It keeps inputs uncontrolled and reads their values through refs, so typing doesn't re-render the whole form. [Controlled vs uncontrolled](./typescript-react-nextjs-from-Talent-Pipeline-Tracker.md#60-controlled-vs-uncontrolled-components-lifting-state-up) is the underlying idea.

**Interview Q:** *Why keep the tag being typed in `useState` instead of in the form?*

It isn't a value of the form until it's confirmed. Only the finished array should be validated and submitted. Keeping the draft local also means each key press re-renders only this component.

**Interview Q:** *Why pass a new array to `field.onChange` instead of calling `push`?*

`push` changes the array the form already holds, so the state changes without going through the library and React sees the same reference. Spread and `slice` return a new array and leave the old one alone.

**Interview Q:** *Why is the tag text a safe `key` here?*

Duplicates are rejected before a tag is added, so each value is unique, and the key stays with its tag. A key has to be unique among its siblings, and an index wouldn't stay with the item if the list changed in the middle.

**Interview Q:** *If someone types a tag and clicks Publish straight away, why isn't the tag lost?*

Pressing the button moves focus away from the input, so `blur` fires before `click`. `onBlur` adds the draft to the form first, and publishing then reads the updated values.

**Interview Q:** *When do you use `useController` instead of `register`?*

`register` is for native inputs. `useController` is for custom components that don't expose a normal input, or whose form value isn't what's typed, like a tags box that stores an array.

**Interview Q:** *How do you make one field required based on another in Zod?*

Use `superRefine` on the object, which can read all the fields. Add an issue with a `path` so the error appears on the right field.

**Interview Q:** *Why doesn't the upload request set a `Content-Type` header?*

The browser has to generate the `multipart/form-data` boundary and add it to the header. Setting the header by hand leaves the boundary out, so the server can't split the parts.

**Interview Q:** *If you validate with Zod in the browser, do you still need server validation?*

Yes. Browser validation is for user experience and can be bypassed by calling the API directly. Only the server can enforce the rules.

**Interview Q:** *Walk through what happens when the user clicks Continue on step 2 with valid fields.*

The form's submit event calls `handleSubmit`, which cancels the browser's submit and calls `goNext`. `trigger` validates step 2 against the current schema and returns `true`. The time is saved in the ref, and `setStep` moves to step 3. Nothing is sent to the server.

**Interview Q:** *Does `fetch` reject on a 404 or 500?*

No. It only rejects when the request can't complete, like a network failure. For HTTP errors the promise resolves, so you have to check `res.ok` or `res.status`.

**Interview Q:** *What does `form.handleSubmit(publish)(e)` do?*

`handleSubmit` is a higher-order function: it takes your callback and returns an event handler. The second call runs that handler with the event, which validates and then calls `publish`.

**Interview Q:** *Why write `setStep((current) => current + 1)` instead of `setStep(step + 1)`?*

The updater gets the latest queued state, so it stays correct when several updates are batched or when the function has waited on an `await`. `setStep(step + 1)` uses the value from the render that created the function, which can be out of date.

**Interview Q:** *How do you prevent a form from being submitted twice?*

Use layers. Disable the button while submitting, which covers normal clicks. A ref lock closes the short gap before that re-render, because a ref updates immediately. The server has the final say, using a unique key or an idempotency key, because the browser can't be trusted to send only one request.

**Interview Q:** *Does a type assertion like `as Path<T>` check the value?*

No. It's erased at compile time and only changes what TypeScript believes, so a wrong value still reaches the code at runtime.

**Interview Q:** *Why put cleanup code in `finally`?*

It runs however the `try` block ends, including an early `return` or a thrown error, so loading state can't stay on.

**Interview Q:** *What can go wrong when a request writes to two systems, like Cloudinary and MongoDB?*

One can succeed while the other fails, and there's no shared transaction, so data is left behind. Order the steps carefully and undo the first write if the second one fails.

### 12. React Hook Form: key concepts and when each API re-renders

The concepts come from the [React Hook Form docs](https://react-hook-form.com/). The snippets come from the create event form in #10.

**The main idea.** React Hook Form keeps form values out of React's render cycle. Inputs are uncontrolled, and each component subscribes only to the values or state it reads, so typing in one field doesn't re-render the whole form. Rules go either on `register` or in an external schema through a resolver. The library has no dependencies, and its state is local to the form.

Most questions about the library come down to which API to use and what it re-renders.

| Need | API | What re-renders |
|---|---|---|
| Connect a native input | `register` | Nothing while typing |
| Connect a custom input | `useController` or `Controller` | That component |
| Show a value in the UI | `useWatch` | Only the component that calls it |
| Show a value from the top of the form | `watch` | The component that calls `useForm` |
| Read a value once, in a handler | `getValues` | Nothing |
| Run a side effect on change, like autosave | `subscribe` | Nothing |
| Read errors, dirty or touched state | `formState` or `useFormState` | Only for the properties you read |
| Repeat a group of fields | `useFieldArray` | The component that calls it |
| Share the form with a deep tree | `FormProvider` and `useFormContext` | Depends on what each child reads |

**What `register` returns.** `register("date")` returns `name`, `onChange`, `onBlur` and `ref`, and the spread passes them to the input. There's no `value` among them, which is what keeps the input uncontrolled. A wrapper component has to pass all four on to the real `<input>`. `Input` does that with `...props`, and since React 19 `ref` arrives as an ordinary prop, so it doesn't need `forwardRef`.

```tsx
// components/createEvent/WhenWhereStep.tsx
<Input id="event-date" label="Date" type="date" required error={errors.date?.message} {...form.register("date")} />

// components/ui/Input.tsx (shortened)
export const Input = ({ id, label, hint, error, ...props }: InputProps) => (
  <Field id={id} label={label} hint={hint} error={error} required={props.required}>
    <input id={id} {...props} />
  </Field>
);
```

The `required` prop here only shows the asterisk. The form has `noValidate`, so the browser doesn't enforce it, and the rule itself lives in the Zod schema.

**Reading a value.** The location step has to change what it shows when the format changes, so it subscribes with `useWatch`. Adding an agenda row and publishing only need the value at that moment, so they use `getValues`, which doesn't subscribe to anything.

```ts
// components/createEvent/WhenWhereStep.tsx: the UI depends on it
const mode = useWatch({ control: form.control, name: "mode" });

// components/createEvent/AgendaFields.tsx: read once, inside a click handler
const current = form.getValues("agenda");
```

**One watched value decides which fields appear.** The format isn't copied into `useState`, because React Hook Form already holds it and a second copy could drift out of sync. Changing the switch updates the form value, `useWatch` re-renders this one component, and the conditions below pick the fields.

```tsx
// components/createEvent/WhenWhereStep.tsx
{mode !== "online" && (/* Venue and City */)}
{mode !== "in-person" && (/* Online link */)}
```

| `mode` | Venue and City | Online link |
|---|---|---|
| `in-person` | Yes | No |
| `online` | No | Yes |
| `hybrid` | Yes | Yes |

Hiding a field doesn't change the rules, so the schema has to apply the same condition. That's why `whenWhereSchema` checks venue and city in a `superRefine` that returns early for online events.

**`formState` only tracks what you read.** It's wrapped in a Proxy, and reading a property during render is what subscribes the component to it. Each step reads `errors` this way.

```ts
// components/createEvent/WhenWhereStep.tsx
const { errors } = form.formState;
```

Two mistakes follow from this. Reading a property only inside a handler doesn't subscribe to it, so it can be out of date. A short-circuit like `!formState.isDirty || !formState.isValid` may never read the second property, so the docs say to destructure the values first.

**When validation runs.** `mode` sets when validation runs before the first submit, and `reValidateMode` sets when it runs after one.

| `mode` | Validates |
|---|---|
| `onSubmit` (default) | On submit |
| `onBlur` | When a field loses focus |
| `onChange` | On every change, which the docs warn can be expensive |
| `onTouched` | On the first blur, then on every change |
| `all` | On blur and on change |

`reValidateMode` defaults to `onChange`. It only starts after a real submit, and Continue calls `trigger` instead of submitting. That's why the form clears each field's error by hand when it's edited (see `handleChange` in #10).

**A resolver replaces the built-in rules.** With a resolver, rules like `required` or `min` on `register` aren't used. All the rules live in the schema, which keeps them in one place and lets the type and the checks be written together.

```ts
// hooks/useCreateEventForm.ts
const form = useForm<EventFormValues>({
  resolver: zodResolver(STEP_SCHEMAS[step - 1]) as unknown as Resolver<EventFormValues>,
  defaultValues: EVENT_FORM_DEFAULTS,
});
```

**`defaultValues` for the whole form.** The docs recommend this over a `defaultValue` on each input. The values are cached, so changing the object later does nothing, and `reset` is how you change them. Avoid `undefined` as a default, because it conflicts with controlled inputs.

```ts
// after a successful publish
form.reset(EVENT_FORM_DEFAULTS);
```

**Unmounted fields keep their values.** `shouldUnregister` defaults to `false`, so a field that disappears keeps its value in the form. The venue and city inputs unmount when the event is online, but anything typed there is still in the form. The code that builds the request has to leave those values out itself.

```tsx
// components/createEvent/WhenWhereStep.tsx
{mode !== "online" && <Input id="event-venue" label="Venue" {...form.register("venue")} />}
```

```ts
// lib/event-form.ts
if (values.mode !== "online") {
  data.append("venue", values.venue.trim());
  data.append("location", values.location.trim());
}
```

**Repeating rows.** `useFieldArray` is the library's tool for rows that can be added, removed or reordered, and it generates an `id` for each row to use as the `key`. The agenda only ever adds rows at the end, so it uses `useWatch` and `setValue`, and the index is a stable key. Removing or reordering rows would be the point to switch to `useFieldArray`.

```ts
// components/createEvent/AgendaFields.tsx
const rows = useWatch({ control: form.control, name: "agenda" });

const addRow = () => {
  const current = form.getValues("agenda");
  form.setValue("agenda", [...current, { time: "", item: "" }]);
};
```

**Interview Q:** *What's the difference between `watch`, `useWatch` and `getValues`?*

`watch` re-renders at the level of `useForm`, so watching a lot of fields can re-render the whole form on each key press. `useWatch` re-renders only the component that calls it. `getValues` returns the current value without subscribing, so it suits event handlers.

**Interview Q:** *Why not use `getValues("mode")` to decide which fields to show?*

`getValues` reads the value once and doesn't subscribe to it. Nothing would re-render when the mode changed, so the old fields would stay on screen. `useWatch` subscribes, so the component updates with the value.

**Interview Q:** *Why can `{count && <List />}` print a `0` on the page?*

`&&` returns the left side when it's falsy, and React renders the number `0`, while it skips `false`, `null` and `undefined`. Make the left side a real boolean, as in `count > 0 && <List />`. A comparison like `mode !== "online"` is already safe.

**Interview Q:** *What's the difference between `mode` and `reValidateMode`?*

`mode` controls validation before the first submit, and defaults to `onSubmit`. `reValidateMode` controls it after a submit, and defaults to `onChange`, so an error clears as soon as the user fixes it.

**Interview Q:** *Why might `formState.isValid` not update?*

`formState` is a Proxy that subscribes only to properties read during render. If `isValid` is read only in a handler, or sits behind a short-circuit that skips it, the component isn't subscribed. Destructure it at the top of the render.

**Interview Q:** *What's the difference between `handleSubmit` and `trigger`?*

`handleSubmit` is the submit flow: it validates, then calls your success or error callback, and updates the submit state. `trigger` only runs validation and returns whether it passed, which suits moving between the steps of a form.

**Interview Q:** *How do you fill a form with data loaded from an API?*

Pass an async function as `defaultValues`, call `reset` when the data arrives, or use the `values` prop. `values` resets the form when the data changes, which replaces what the user typed unless you set `resetOptions: { keepDirtyValues: true }`.

**Interview Q:** *Can you use a resolver and rules on `register` together?*

No. A resolver replaces the built-in validators, so all the rules have to be in the schema.

**Interview Q:** *What does `shouldUnregister` do, and what's the default?*

It decides whether a field's value is removed when its input unmounts. The default is `false`, so values are kept. That helps multi-step forms, but values from hidden fields can end up in the submission unless you filter them.

**Interview Q:** *Why use `field.id` as the key with `useFieldArray` instead of the index?*

The index changes when rows are removed or reordered, so React would attach the wrong input to the wrong row. The `id` stays with the row. An index is only safe when rows are added at the end and never move.

**Interview Q:** *What are the main rules for `useFieldArray`?*

Each entry must be an object, not a primitive, and new entries need default values for all their inputs. Don't run actions like `append` and `remove` one after another in the same handler, don't use two instances with the same `name`, and don't combine it with `shouldUnregister: true`.

**Interview Q:** *When would you use `FormProvider` and `useFormContext`?*

When the form is nested deeply enough that passing it as a prop gets awkward. My form is only one or two levels deep, so it passes `form` directly, which makes each component's dependency visible. `useFormContext` also ties a component to one form shape, so an input reused across forms is better built with `useController`.

**Interview Q:** *What does a custom input need in order to work with `register`?*

`register` returns `name`, `ref`, `onChange` and `onBlur`, so the component has to pass all four to the real input, including the `ref`. Without the `ref`, the library can't read the value or focus the field. A component with no native input underneath, like a custom select, should use `useController` instead.

### 13. Zod: schemas, parsing, refinements and inferred types

The concepts come from the [Zod docs](https://zod.dev/), for Zod 4. Snippets with a file path are from StackMeet. Snippets marked **General example** aren't in the project. The `trim` order, the refinement table, the issue path, unknown keys, the `FileList` error, chained schemas being new objects, `z.string()` accepting empty values, `z.enum`, blank agenda rows and the date example were checked by running them against Zod 4.6.7.

**The main idea.** TypeScript only checks code at compile time, and its types are gone at runtime, so it can't tell you whether a form value or an API response is what you expected. Zod checks real data at runtime. You describe the shape once as a schema, Zod validates values against it, and TypeScript can infer the static type from that same schema.

**A schema is built by chaining checks.** Each step's schema is a `z.object`, and each field is a chain. The `required` helper exists because the same chain is needed on many fields.

```ts
// lib/event-form.ts
const required = (message: string) => z.string().trim().min(1, message);

const basicsSchema = z.object({
  title: required("Add a title to continue.").max(100, "Keep the title under 100 characters."),
  overview: required("Add an overview to continue.").max(500, "Keep the overview under 500 characters."),
});
```

**Schemas are plain values, and each method returns a new one.** `.max()` doesn't change the schema it's called on, so `required` can be shared safely. Because a schema is just a value, it can be returned from a function, nested inside another schema, or kept in an array. The file does all three.

```ts
// lib/event-form.ts
required("Add a title to continue.").max(100, "Keep the title under 100 characters."); // a function returning a schema
tags: z.array(z.string()), agenda: z.array(agendaRowSchema),                           // a schema inside a schema
export const STEP_SCHEMAS = [basicsSchema, whenWhereSchema, audienceSchema];           // schemas in an array
```

| Piece | What it accepts |
|---|---|
| `z.string()` | Any string, including `""` |
| `required(...)` | A string with something left after trimming |
| `z.enum([...])` | Only the listed values, and its type is their union rather than `string` |
| `z.array(schema)` | An array whose every item passes `schema`, including an empty array |
| `z.custom<T>(fn, message)` | Whatever `fn` approves, typed as `T` |

**Order matters in a chain.** `trim` changes the value, and the checks after it see the changed value. With `min` first, a title of only spaces passes.

```ts
// General example
z.string().trim().min(1).safeParse("   ");   // fails: too_small
z.string().min(1).trim().safeParse("   ");   // passes, and the result is ""
```

The output is trimmed too, but the form publishes from `getValues`, which returns the raw values. That's why `toEventFormData` calls `.trim()` itself.

**`parse` throws, `safeParse` returns.** `safeParse` returns a discriminated union, so checking `success` narrows the result to either the data or the error. That suits expected failures like user input. Use the async versions when a refinement or transform is async. The React Hook Form resolver handles this by calling `parseAsync` by default.

```ts
// General example
const result = schema.safeParse(input);
if (!result.success) {
  return Response.json({ errors: z.flattenError(result.error).fieldErrors }, { status: 400 });
}
result.data;   // typed and validated
```

**Each problem is an issue with a `path`.** An issue records what went wrong and where. The path can go through arrays, which is how an agenda error reaches the right row: `["agenda", 1, "item"]` becomes `errors.agenda[1].item` in React Hook Form.

**Rules across fields go in a refinement.** A check on one field can't see the others, so a rule that compares fields goes on the object. `refine` adds one check, and `superRefine` can add several issues on different paths.

```ts
// lib/event-form.ts
const agendaRowSchema = z
  .object({ time: z.string(), item: z.string() })
  .superRefine(({ time, item }, ctx) => {
    if (Boolean(time.trim()) === Boolean(item.trim())) return;
    const timeIsMissing = !time.trim();
    ctx.addIssue({
      code: "custom",
      path: [timeIsMissing ? "time" : "item"],
      message: timeIsMissing ? "Choose a time for this item." : "Add an item for this time.",
    });
  });
```

**Loose field, strict refinement.** A field that's only sometimes required can't use `required`, because that would also fail for online events. So `venue` is a plain `z.string()`, which only promises the type, and the refinement adds the "must be filled in" rule when the format needs it. `z.string()` doesn't trim, so the refinement calls `.trim()` itself to catch a venue of only spaces.

```ts
// lib/event-form.ts
venue: z.string(),
// ...
.superRefine(({ mode, venue, location }, ctx) => {
  if (mode === "online") return;
  if (!venue.trim()) ctx.addIssue({ code: "custom", path: ["venue"], message: "Add a venue to continue." });
  if (!location.trim()) ctx.addIssue({ code: "custom", path: ["location"], message: "Add a city to continue." });
});
```

**When a refinement runs.** A refinement only runs once the data has the right types, because its function relies on them. A failed check like `min` doesn't stop it, but a wrong type does.

| Input to `whenWhereSchema` | Issues reported |
|---|---|
| `date: ""` and an empty venue | Both: the `date` error and the `venue` error |
| `date` missing and an empty venue | Only `date`, because the refinement is skipped |

The form always sends strings, so the user sees every error in a step at once.

**Unknown keys are dropped.** `z.object` strips keys that aren't in the schema, and that's why the resolver's output contains only the current step's fields (see #10). `z.strictObject` rejects unknown keys, and `z.looseObject` keeps them.

**`z.custom` for types Zod doesn't model.** A file input's value is a `FileList`. `z.custom` takes a check function, which only runs during validation. `z.instanceof(FileList)` would read `FileList` as soon as the module loads, and client components are also rendered on the server, where `FileList` doesn't exist. Running it there throws `ReferenceError: FileList is not defined`.

```ts
// lib/event-form.ts
image: z.custom<FileList>((value) => value instanceof FileList && value.length > 0, "Add a cover image to continue."),
```

**A passing check only proves what it checks.** `required` on the date only means something was entered, so `"not-a-date"` and `"2001-01-01"` both pass it. The date input limits what a browser user can pick, but it doesn't stop a date in the past. The image rule only proves a file was chosen. `accept="image/*"` just filters the file picker, so the file's type and size still have to be checked on the server.

To accept only real dates that haven't passed, combine a format check with a refinement. An empty value reports both issues, because a failed format check doesn't stop a refinement, and React Hook Form shows the first one.

```ts
// General example
const startOfToday = () => new Date(new Date().setHours(0, 0, 0, 0));

const eventDate = z.iso
  .date("Choose a date.")
  .refine((value) => new Date(`${value}T00:00`) >= startOfToday(), "Choose a date that hasn't passed.");
```

**Validating and building the request are separate jobs.** The schema decides whether the values are acceptable, and `toEventFormData` decides what gets sent. A blank agenda row is valid, because the rule only rejects a row with one side filled in, and the form starts with one blank row. The row is removed when the request is built.

```ts
// lib/event-form.ts
values.agenda
  .map(({ time, item }) => ({ time: time.trim(), item: item.trim() }))
  .filter(({ time, item }) => time && item)
```

**Inferring the type.** `z.infer` gives the type a schema produces, so the type and the rules can't drift apart. StackMeet writes `EventFormValues` by hand because the rules are split over three schemas, and that's the reason for the cast on the resolver in #10. When a schema transforms its input, the input and output types differ, so `z.input` and `z.output` read each one.

```ts
// General example
const Player = z.object({ username: z.string(), xp: z.number() });
type Player = z.infer<typeof Player>;   // { username: string; xp: number }

const length = z.string().transform((value) => value.length);
type In = z.input<typeof length>;       // string
type Out = z.output<typeof length>;     // number
```

**Interview Q:** *What does Zod give you that TypeScript doesn't?*

TypeScript's types are erased at compile time, so it can't check data arriving at runtime, such as form input or an API response. Zod validates that data, and `z.infer` turns the same schema into a static type.

**Interview Q:** *What's the difference between `parse` and `safeParse`?*

`parse` returns the data or throws a `ZodError`. `safeParse` never throws for invalid data and returns `{ success, data }` or `{ success, error }`. I use `safeParse` for user input, where failure is normal.

**Interview Q:** *What's the difference between `refine` and `superRefine`?*

`refine` is one check that returns true or false and produces one custom issue. `superRefine` receives `ctx` and can add any number of issues, each with its own `path`. Neither should throw.

**Interview Q:** *Why might a cross-field refinement not run?*

Refinements are skipped when a non-continuable issue already exists, such as a field with the wrong type or a missing field. Failed checks like `min` are continuable, so they don't block it. In Zod 4, the `when` option can make a refinement run anyway.

**Interview Q:** *What happens to keys that aren't in a `z.object` schema?*

They're stripped from the result by default. `z.strictObject` turns them into an error, and `z.looseObject` keeps them. Stripping is useful on an API, because a client can't slip in a field like `role`.

**Interview Q:** *What's the difference between `transform` and `z.coerce`?*

`z.coerce` converts the input before validating, using a constructor like `Number(input)`. `transform` runs after validation and can return any type. Coercion has traps: `z.coerce.number()` turns `""` into `0`, and `z.coerce.boolean()` turns `"false"` into `true`, because a non-empty string is truthy.

**Interview Q:** *What's the difference between `default`, `prefault` and `catch`?*

`default` returns its value when the input is `undefined`, without parsing it. `prefault` also applies to `undefined`, but runs its value through the schema. `catch` returns its value when validation fails, whatever the input was.

**Interview Q:** *What's the difference between `optional`, `nullable` and `nullish`?*

`optional` allows `undefined`, `nullable` allows `null`, and `nullish` allows both.

**Interview Q:** *When would you use `z.discriminatedUnion` instead of `z.union`?*

When every option has a shared key with a literal value, like `status: "success"` or `status: "failed"`. A plain union tries each option in order, and a discriminated union uses the key to pick the right one, which is faster and gives clearer errors.

**Interview Q:** *How do you reuse a schema for create and update?*

Derive from one base with `pick`, `omit`, `partial` or `extend`. For example, `.omit({ id: true })` for create and `.partial()` for update. `extend` can overwrite fields and throws on a schema that has refinements, so `safeExtend` or a spread of `.shape` is needed there.

**Interview Q:** *Does `z.string()` reject an empty string?*

No. It only checks the type, so `""` passes. `.min(1)` rejects it, but a value of only spaces still passes unless `.trim()` comes before `.min(1)`.

**Interview Q:** *If you call `.max(100)` on a shared schema, does it affect other code using that schema?*

No. Zod schemas are immutable, so each method returns a new schema and the original keeps its rules. That's what makes a shared base or helper safe.

**Interview Q:** *Why use `z.enum` instead of `z.string()` for a fixed set of values?*

A bad value is rejected at runtime, and the inferred type is a union like `"online" | "in-person" | "hybrid"` instead of `string`, so TypeScript can check how the value is used too.

**Interview Q:** *How do you make a field required only under some condition?*

Give the field a loose schema like `z.string()`, then add the rule in a `refine` or `superRefine` on the object, which can read the other fields. Set `path` to the field so the error appears in the right place.

**Interview Q:** *Does `accept="image/*"` on a file input validate the file?*

No. It only filters what the file picker shows, and a user can switch the picker to all files or call the API directly. Check the type and size on the server before storing the file.

**Interview Q:** *Why does `.filter(({ time, item }) => time && item)` work when the callback returns a string?*

`filter` only cares whether the result is truthy. `&&` returns `""` if either side is empty, which is falsy, and a non-empty string otherwise, which is truthy.

**Interview Q:** *What does `values.image?.[0]` do when `image` is `null`?*

Optional chaining also works with bracket access. If `image` is `null` or `undefined`, the expression returns `undefined` instead of throwing, so the following `if (image)` skips the append.

**Interview Q:** *What's the danger of `z.custom` with no function?*

Without a validation function it accepts any value, so the field gets the right static type with no runtime check.

**Interview Q:** *Can the browser and the server share one schema?*

Yes, and it keeps the rules in one place, as long as the schema only uses things both environments have. My step schemas use `FileList`, which exists only in the browser, so they can't run on the server as written. The API route relies on the Mongoose model instead.

**Interview Q:** *How do you turn a `ZodError` into something a form can show?*

`z.flattenError` returns `formErrors` and `fieldErrors`, which suits flat forms. `z.treeifyError` mirrors a nested schema, and `z.prettifyError` makes one readable string for logs. With React Hook Form, `zodResolver` does this mapping for you.

**Interview Q:** *What changed in Zod 4 that you'd notice in code?*

String formats moved to the top level, like `z.email()` instead of `z.string().email()`. Custom messages use `error` instead of `message`, which still works but is deprecated. Error helpers became functions like `z.flattenError(error)`.

---

## Async Server Components

### 14. The event page: an async Server Component, `Promise.all`, `<Suspense>` and an explicit return type

**The main idea.** The event page is split in two. The page itself is synchronous and only draws a `<Suspense>` boundary. Inside it, an async Server Component awaits the data, reading the database directly with no API call, and returns the JSX. The `cacheComponents` reason for this split is in #6. This section covers how the data loading inside it works.

```tsx
// app/events/[slug]/page.tsx
const EventDetailsContent = async ({ params }: EventPageProps): Promise<ReactElement> => {
  const { slug } = await params;

  const event = await getEventBySlug(slug).catch((error) => {
    console.error("Loading the event failed:", error);
    return null;
  });
  if (!event || !event.description || !event.image) return notFound();

  const [similarEvents, bookingCount] = await Promise.all([
    getSimilarEvents(event).catch((error): EventRecord[] => { console.error(error); return []; }),
    getBookingCount(event._id).catch((error) => { console.error(error); return 0; }),
  ]);

  return (
    <section id="event">
      <EventContent event={event} />
      <BookForm event={event} bookingCount={bookingCount} /> {/* the client part */}
      <SimilarEvents events={similarEvents} />
    </section>
  );
};

const EventDetailsPage = ({ params }: EventPageProps) => (
  <Suspense fallback={<div>Loading event...</div>}>
    <EventDetailsContent params={params} />
  </Suspense>
);
```

**`async` always returns a Promise.** Even when the function body returns plain JSX, calling an `async` function gives back a Promise of that value. `await` pauses the function until a Promise settles. A Promise is *pending*, then either *fulfilled* with a value or *rejected* with an error.

```ts
async function getEvent() {
  return { title: "React Conference" };
}
// return type: Promise<{ title: string }>
```

**Why this component can be `async`.** It's a Server Component: there's no `"use client"`, so it runs only on the server. Server Components can be `async` and `await` data while rendering, and here they call `getEventBySlug` from the `server-only` data layer directly, so the database credentials never reach the browser ([API notes #7](../backend/nextjs-api-from-StackMeet.md#7-import-server-only-and-the-data-access-layer)). Client Components can't be `async`, and Server Components can't use `useState` or `useEffect`. `BookForm` needs state and a submit handler, so it's a Client Component that this Server Component renders.

**`Promise.all`: one wait instead of two.** The event has to load first, because the other two queries need its `_id` and `tags`. Those two don't depend on each other, so they start together, and the wait is about as long as the slower one instead of both added up ([Talent Pipeline notes #47](./typescript-react-nextjs-from-Talent-Pipeline-Tracker.md#47-promises-and-promiset)).

```text
getEventBySlug ──▶ getSimilarEvents ─┐
                   getBookingCount  ─┴─▶ render
```

"At the same time" means *concurrent*: both requests are waiting on the database together. It doesn't mean JavaScript runs them in parallel on two CPU cores.

`Promise.all` rejects as soon as **any** input rejects. Each query has its own `.catch` with a safe default (`[]`, `0`), so a failed similar-events query leaves that section empty instead of failing the whole page. The `(error): EventRecord[]` annotation on the catch tells TypeScript the fallback has the same type as the success value.

**A `.catch` on each promise.** The full call from the page:

```ts
const [similarEvents, bookingCount] = await Promise.all([
  getSimilarEvents(event).catch((error): EventRecord[] => {
    console.error("Loading similar events failed:", error);
    return [];
  }),
  getBookingCount(eventId).catch((error) => {
    console.error("Loading the booking count failed:", error);
    return 0;
  }),
]);
```

`.catch()` returns a **new** Promise. If the original succeeds, the callback is skipped and the value passes through. If it rejects, the callback runs, and whatever it returns becomes the new Promise's value, so a failure turns into a success with the fallback. (If the callback throws, the new Promise rejects.) `Promise.all` only sees promises that fulfill, so it fulfills too:

| Similar events | Booking count | Result |
|---|---|---|
| succeeds | succeeds | `[events, 12]` |
| fails | succeeds | `[[], 12]` |
| succeeds | fails | `[events, 0]` |
| fails | fails | `[[], 0]` |

Results come back in the order of the input array, not the order the queries finish in, so the destructuring always matches each value to its query.

**Reading `(error): EventRecord[] =>`.** `EventRecord[]` is the callback's **return type**, not the type of `error`. It's the same syntax as `const getNames = (): string[] => [...]`. Without it, the empty `[]` is inferred as `never[]`, and the result's type becomes `EventRecord[] | never[]`. The booking count needs no annotation, because `0` is inferred as `number`. `error` itself is typed `any`, because JavaScript can reject with any value, not only an `Error`.

**`0` is a misleading fallback.** "0 people have booked" claims something nobody knows when the query failed. **Planned fix:** return `null` and hide the count. `[]` is fine for similar events, because an empty section is hidden, so the user sees the same thing either way. The `console.error` keeps the failure visible to monitoring.

**What `<Suspense>` does and doesn't do.** `<Suspense>` is a loading boundary. While anything inside it is still waiting, React shows the `fallback`. When the content is ready, React swaps it in, and with server rendering it streams that HTML to the browser as a later chunk.

| `<Suspense>` does | `<Suspense>` doesn't |
|---|---|
| Shows `fallback` while its children are waiting | Make a component async |
| Swaps in the real content when it's ready | Pause, cancel or speed up the request |
| Lets the rest of the page stream first | Notice a `fetch` inside `useEffect` |
| Works with async Server Components and Suspense-aware data sources | Handle errors (that's an error boundary, `error.tsx`) |

`fallback` takes a `ReactNode`, not a function: `fallback={<LoadingEvent />}`, never `fallback={() => ...}`. It also needs no `useState` of its own, because React decides when to show it.

**`<Suspense>` vs. a `useState` loading flag.**

| | `<Suspense>` | `useState` + `useEffect` |
|---|---|---|
| Who tracks "loading" | React | You, with a flag |
| Works in a Server Component | Yes | No |
| Loading UI | The `fallback` prop | `if (loading) return <Spinner />` |
| Streams server HTML | Yes | No, the data loads after the page in the browser |

**Where the boundaries go matters.** This page has **one** boundary, and `EventDetailsContent` awaits all three queries before it returns anything. So the event's title and description wait for the similar-events query too, even though that section sits at the bottom of the page.

**Not in the project:** give the slow, less important section its own component and its own boundary, so the main content appears without waiting for it:

```tsx
<Suspense fallback={<EventSkeleton />}>
  <EventDetails slug={slug} />
</Suspense>
<Suspense fallback={<SimilarEventsSkeleton />}>
  <SimilarEventsSection slug={slug} /> {/* loads its own data */}
</Suspense>
```

This only helps if each component loads its own data. If the parent still awaits everything and passes it down as props, the boundaries have nothing to wait on separately. Too many boundaries go wrong the other way: the page fills in piece by piece and moves around.

**The explicit return type: `Promise<ReactElement>`.** TypeScript usually infers a component's return type, and `async` components don't need an annotation. Here VS Code showed this error while `npx tsc --noEmit` passed:

```text
'EventDetailsContent' implicitly has type 'any' because it does not have a type annotation
and is referenced directly or indirectly in its own initializer. (TS7022)
```

TS7022 means the compiler went in a circle: to work out the type of `EventDetailsContent`, it needed a type that depended on `EventDetailsContent` itself, so it gave up and used `any`. Writing the return type breaks the circle, because the compiler no longer has to infer it.

```tsx
import { Suspense, type ReactElement } from "react";

const EventDetailsContent = async ({ params }: EventPageProps): Promise<ReactElement> => { /* ... */ };
```

`return notFound()` still type-checks: `notFound()` returns `never` (it throws to show the 404 page), and `never` fits any return type. `ReactElement` is narrower than `ReactNode` (see #11), which is fine here because this component always returns JSX.

**Known issue: a database error becomes a 404.** `getEventBySlug(...).catch(() => null)` turns *any* failure into `null`, and `null` leads to `notFound()`. If MongoDB is down, a real event shows "not found" instead of an error page. **Planned fix:** catch only for the similar events and booking count, which are optional, and let a failure on the main event throw to an `error.tsx` boundary.

| Outcome | Next.js tool |
|---|---|
| Still loading | `<Suspense>` or `loading.tsx` (a route-level Suspense boundary) |
| The thing doesn't exist | `notFound()` → `not-found.tsx` |
| Something broke | a thrown error → `error.tsx` |

**Interview Q:** *What does an `async` function return?*

Always a Promise, even when the body returns a plain value. The caller gets the value with `await` or `.then()`.

**Interview Q:** *Why can a Server Component be `async` and a Client Component can't?*

A Server Component renders once on the server, so React can wait for it and send the result. A Client Component re-renders in the browser on every state change, and rendering there must be synchronous. Client-side data goes through hooks, Suspense-aware libraries or the `use()` hook.

**Interview Q:** *When would you use `Promise.all`, and what happens if one promise rejects?*

When the requests don't depend on each other. The total wait becomes about the slowest request instead of the sum. If any one rejects, `Promise.all` rejects right away, so either give each promise a `.catch` with a default or use `Promise.allSettled`.

**Interview Q:** *If one promise in `Promise.all` rejects, do all the results fail?*

No. The other promises keep their own results, but `Promise.all` itself rejects, so you never receive them. If each promise has its own `.catch` returning a fallback, no rejection reaches `Promise.all`, so it fulfills with the successful values plus the fallbacks.

**Interview Q:** *What does `.catch()` return?*

A new Promise. If the callback returns a value, the new Promise fulfills with it, so `getBookingCount(id).catch(() => 0)` fulfills with `0` on failure. If the callback throws, it rejects. If the original succeeded, the callback is skipped and the value passes through.

**Interview Q:** *Per-promise `.catch` or one `try/catch` around `Promise.all`?*

One `try/catch` loses every result when any request fails. A `.catch` on each promise keeps the ones that worked and gives the failed one a fallback. Use one `try/catch` when the page needs every result, and per-promise `.catch` when some data is optional.

**Interview Q:** *In `.catch((error): EventRecord[] => [])`, what is `EventRecord[]`?*

The callback's return type, not the type of `error`. It tells TypeScript the empty `[]` is an array of events, so the result stays `EventRecord[]` instead of `EventRecord[] | never[]`.

**Interview Q:** *What type is `error` in a `.catch` callback?*

`any`, because JavaScript can reject with any value. Treating it as `unknown` and narrowing with `error instanceof Error` is safer before reading `.message`.

**Interview Q:** *In what order does `Promise.all` return its results?*

In the order of the input array, not the order they finish in. That's why `const [a, b] = await Promise.all([...])` reliably matches each value to its request.

**Interview Q:** *When one promise rejects, does `Promise.all` cancel the others?*

No. Promises can't be cancelled, so the other requests keep running and their results are thrown away. To actually stop a `fetch`, pass an `AbortController` signal and call `abort()`.

**Interview Q:** *`Promise.all` vs. `Promise.allSettled`?*

`Promise.all` fulfills with the values when every promise succeeds, and rejects on the first failure. `Promise.allSettled` always fulfills, with `{ status: "fulfilled", value }` or `{ status: "rejected", reason }` for each promise, so you can handle every outcome without a `.catch` on each one.

**Interview Q:** *Is it fine for a failed query to fall back to `0` or `[]`?*

Only when the fallback can't be mistaken for real data. "0 people have booked" claims something nobody knows after a failure, so `null` with the count hidden is more honest. `[]` is fine when an empty result is hidden anyway. Log the failure either way, so monitoring can tell "empty" from "broken".

**Interview Q:** *Does `<Suspense>` make a request faster?*

No. The request takes just as long. Suspense changes what the user sees in the meantime, and lets the rest of the page arrive first.

**Interview Q:** *What's the difference between `Promise.all` and `<Suspense>`?*

`Promise.all` coordinates the data requests. `<Suspense>` coordinates the loading UI. On this page, `Promise.all` runs two queries together, and `<Suspense>` shows "Loading event..." until all of them are done.

**Interview Q:** *Why would you use more than one Suspense boundary?*

So a slow, less important section doesn't hold up the main content. Each section that loads its own data gets its own boundary and appears when it's ready.

**Interview Q:** *Will `<Suspense>` show its fallback for a `fetch` inside `useEffect`?*

No. The effect runs after the component has already rendered, so nothing is suspended. You'd manage that loading state yourself, or use a Suspense-aware data library.

**Interview Q:** *What's the difference between `loading.tsx`, `error.tsx` and `not-found.tsx`?*

`loading.tsx` is a Suspense fallback for a whole route segment. `error.tsx` is an error boundary for thrown errors. `not-found.tsx` is shown when `notFound()` is called. They cover three different outcomes: waiting, broken and missing.

**Interview Q:** *What does TS7022 "implicitly has type 'any' ... referenced in its own initializer" mean, and how do you fix it?*

TypeScript needed the variable's type in order to infer that same type, so it fell back to `any`. Add an explicit annotation, usually the return type, so nothing has to be inferred.

**Interview Q:** *Why is catching every error and returning `null` risky in a data loader?*

It mixes up "not found" and "failed". A database outage then shows a 404 instead of an error page, which hides the real problem from users and from monitoring.

---

## TypeScript unions

### 15. `never` in an exclusive union, and discriminated unions

**The main idea.** The event API's edit and delete handlers first call a helper that checks sign-in, finds the event and checks permission. The helper returns **either** an error response **or** the event, never both. The return type is a union where each shape forbids the other shape's keys with `?: never`.

```ts
// app/api/events/[slug]/route.ts
type AuthorizedEventResult =
  | { error: NextResponse; event?: never; slug?: never }   // failed: 401, 403 or 404
  | { error?: never; event: IEvent; slug: string };         // allowed: the loaded event

const result = await getAuthorizedEvent(params);
if ("error" in result) return result.error!;   // the "!" is needed, see below
const { event } = result;
```

| Object | Allowed? |
|---|---|
| `{ error }` | ✅ the failure shape |
| `{ event, slug }` | ✅ the success shape |
| `{ error, event, slug }` | ❌ matches neither shape |
| `{}` or `{ event }` alone | ❌ a required key is missing |

**What `?` and `never` each do.** `?` decides whether the key is required. `never` decides which values it may hold, and `never` has none. So `event?: never` means "may be left out, and can't be given a real value". Without the `?`, `event: never` would be required yet impossible to fill, and no object could match.

```ts
data: number;   // required number
data?: number;  // optional number
data?: never;   // optional, and can't hold a value
```

**Why not plain optional fields?** `{ error?: NextResponse; event?: IEvent; slug?: string }` would also accept `{}` and `{ error, event, slug }`, so nothing would stop a helper from returning a contradictory result.

**A weakness I found: why the `!` is needed.** The success shape allows `error` to be present as `undefined`. So `"error" in result` doesn't prove which shape you have, `result.error` stays `NextResponse | undefined`, and the code needs the non-null assertion `!`. Checking the value, `if (result.error) return result.error;`, narrows correctly without it. Also, unless `exactOptionalPropertyTypes` is on, `{ error: undefined, event, slug }` still compiles, so `?: never` stops real values but not the key itself.

**The clearer alternative: a discriminated union.** Give every shape a shared literal field. Checking that one field tells TypeScript exactly which shape you have:

```ts
type AuthorizedEventResult =
  | { success: false; error: NextResponse }
  | { success: true; event: IEvent; slug: string };

const result = await getAuthorizedEvent(params);
if (!result.success) return result.error;  // no "!", no "?: never"
result.event.save();                       // TypeScript knows this is the success shape
```

The same `?: never` pattern is used for `ParsedUpdates` in `lib/events/edit.ts`, where the route checks `if (!updates)` to narrow by value.

**`never`, `void`, `undefined` and `null` compared:**

| Type | Meaning |
|---|---|
| `never` | No possible value: the code never finishes normally (`function fail(): never { throw … }`) |
| `void` | A function's return value isn't meant to be used |
| `undefined` | A real value meaning "not set" |
| `null` | A real value meaning "empty on purpose" |

**Interview Q:** *What does `never` mean in TypeScript?*

A type with no possible values. A function that always throws or loops forever returns `never`. On an object property, `key?: never` means the key can't hold a value, so it has to be left out.

**Interview Q:** *Why write `event?: never` in a union?*

To make the union exclusive. Each shape forbids the other shape's keys, so an object can't have both `error` and `event`. With plain optional fields, both `{}` and `{ error, event }` would compile.

**Interview Q:** *What do the `?` and `never` each do in `event?: never`?*

`?` decides whether the key is required. `never` decides which values it may hold. Together: may be left out, and can't be given a real value. `event: never` without the `?` would be required yet impossible to fill.

**Interview Q:** *Given `{ error: string; data?: never } | { error?: never; data: number }`, which objects are rejected?*

Only `{ error: "Failed", data: 100 }`. The first shape rejects `data: 100`, and the second rejects `error: "Failed"`, so it matches neither. `{ error: "Failed" }` and `{ data: 100 }` each match one shape.

**Interview Q:** *Does `key?: never` guarantee the key is absent at runtime?*

Not completely. Unless `exactOptionalPropertyTypes` is on, TypeScript still accepts `{ key: undefined }`. It stops meaningful values, but the key can still exist.

**Interview Q:** *Why does `if ("error" in result) return result.error!` need the `!`?*

The success shape allows `error` as an optional `undefined`, so `in` doesn't prove which shape you have, and `result.error` is typed `NextResponse | undefined`. `if (result.error)` checks the value and narrows correctly, with no `!`.

**Interview Q:** *What is a discriminated union?*

A union where every shape has a shared literal field, such as `success: true` or `success: false`, or `kind: "error"` or `kind: "ok"`. Checking that one field tells TypeScript exactly which shape you have, and which other fields exist.

**Interview Q:** *Exclusive union with `never`, or discriminated union?*

A discriminated union is usually clearer: one field states the outcome, narrowing always works, and no `!` or `?: never` keys are needed. The `never` style fits when you can't add a tag field, for example when typing props or data you don't control.

**Interview Q:** *`never` vs `void` vs `undefined` vs `null`?*

`never` has no values: the code never finishes normally. `void` means a function's return value shouldn't be used. `undefined` is a real value meaning "not set", and `null` is a real value meaning "empty on purpose".

**Interview Q:** *What does the non-null assertion `!` do, and why be careful with it?*

It tells TypeScript to treat a value as not `null` or `undefined`, without any runtime check. If you're wrong, the code fails later with an unhelpful error. Narrowing with a real check is safer.

---

## TypeScript function parameters

### 16. Typing a destructured parameter: `{ exempt }: { exempt: boolean }`

A parameter can be destructured and typed in one go. The first braces are **JavaScript destructuring**: they pull `exempt` out of the object passed in. The second braces, after the `:`, are **the TypeScript type** of that whole object.

```ts
// lib/data/event-slots.ts
export async function claimEventSlot(userId: string, { exempt }: { exempt: boolean }): Promise<boolean> {
  const filter = exempt ? { _id: userId } : { _id: userId, eventCount: { $lt: MAX_EVENTS_PER_USER } };
  // ...
}

// app/api/events/route.ts: the caller passes an object
const hasSlot = await claimEventSlot(userId, { exempt: userRole === "admin" });
```

| Part | Meaning |
|---|---|
| `{ exempt }` | Destructure: create a local variable `exempt` from the argument's `exempt` property |
| `:` | Start of the type annotation for the whole parameter |
| `{ exempt: boolean }` | The argument must be an object with a boolean `exempt` property |

It behaves exactly like taking the object and reading the property yourself:

```ts
// Without destructuring
function claimEventSlot(userId: string, options: { exempt: boolean }) {
  console.log(options.exempt);
}

// With destructuring
function claimEventSlot(userId: string, { exempt }: { exempt: boolean }) {
  console.log(exempt);
}
```

**Why pass an object instead of a plain `boolean`?** At the call site, `claimEventSlot(userId, true)` says nothing about what `true` means. `claimEventSlot(userId, { exempt: true })` names it, and more options can be added later without changing the order of the arguments.

**The trap: a `:` inside the pattern renames, it doesn't type.**

```ts
function claimEventSlot(userId: string, { exempt: boolean }) {
  console.log(boolean); // the value of `exempt`, in a variable called `boolean`
}
```

Inside a destructuring pattern, `{ exempt: boolean }` means "take `exempt` and call it `boolean`", the same as `const { exempt: boolean } = options`. No type is declared, so the parameter is implicitly `any`, which `strict` mode reports as an error. That's why the type has to come after the whole pattern: `{ exempt }: { exempt: boolean }`.

For longer types, a named type keeps the signature readable:

```ts
type ClaimOptions = { exempt: boolean };
export async function claimEventSlot(userId: string, { exempt }: ClaimOptions): Promise<boolean> { /* ... */ }
```

**Interview Q:** *What does `{ exempt }: { exempt: boolean }` mean in a parameter list?*

The function takes an object argument. `{ exempt }` destructures its `exempt` property into a local variable, and `: { exempt: boolean }` types the object, so `exempt` must be a boolean.

**Interview Q:** *What does `function f({ exempt: boolean }) {}` do?*

It renames: the `exempt` property is stored in a local variable called `boolean`. It declares no type, so the parameter is implicitly `any`. To type it, write `function f({ exempt }: { exempt: boolean }) {}`.

**Interview Q:** *What happens with `claimEventSlot("user123", { exempt: "false" })`?*

TypeScript rejects it at compile time: `Type 'string' is not assignable to type 'boolean'`. This is a good example of why the type matters. Without it, the string `"false"` would be **truthy** at runtime, so `exempt ? ...` would take the admin branch and skip the limit. Types only exist at compile time, though, so values from outside, like a request body, still need checking at runtime (for example with Zod).

---

## The current time under `cacheComponents`

### 17. "Used `new Date()` before accessing request data": when `Promise.all` starts work too early

A Server Component that reads the current time too early gets this error from Next.js, in the dev overlay and the server log:

```text
Route "/calendar" used `new Date()` before accessing either uncached data (e.g. `fetch()`)
or Request data (e.g. `cookies()`, `headers()`, `connection()`, and `searchParams`).
```

**The rule.** With `cacheComponents: true`, Next.js prerenders a static shell of each page (section 6). The current time is different on every request, so Next.js has to know whether it belongs in that shell. It decides from the order: if a component reads the time **before** any request data, Next.js can't tell, so it reports this error. Reading request data first (`searchParams`, `cookies()`, `headers()`, `connection()`) marks the component as rendered per request, and after that `new Date()` is allowed.

**The original code.** A calendar sidebar needs two things: the topics selected in the URL, and the most-used tags of upcoming events. The two look independent, so both are started at once:

```tsx
// components/calendar/CalendarSidebar.tsx (before)
const CalendarSidebar = async ({ search }: { search: Promise<CalendarSearch> }) => {
  const [{ topics: selected }, popular] = await Promise.all([
    search,                                 // comes from searchParams
    getPopularTags(TOPIC_COUNT).catch(...), // runs today(), which is new Date(), straight away
  ]);
  // ...
};

// lib/data/events.ts
export const today = () => new Date().toISOString().slice(0, 10);
export async function getPopularTags(limit: number) {
  // ...
  { $match: { date: { $gte: today() } } }, // only upcoming events
}
```

**Why it broke.** The array passed to `Promise.all` is built first, so `getPopularTags()` is **called** right away, and its body runs synchronously up to its first `await`. That reads `new Date()` while `search` (the `searchParams` Promise) hasn't resolved yet. `Promise.all` doesn't make things start later. It only waits for them together. The calls themselves start in the order you write them.

**The fix: wait for the request data first, then call the query.**

```tsx
// components/calendar/CalendarSidebar.tsx (after)
const CalendarSidebar = async ({ search }: { search: Promise<CalendarSearch> }) => {
  const { topics: selected } = await search; // 1. request data first
  const popular = await getPopularTags(TOPIC_COUNT).catch((error): string[] => { // 2. now reading the time is allowed
    console.error("Loading the calendar topics failed:", error);
    return [];
  });
  const topics = [...popular, ...selected.filter((topic) => !popular.includes(topic))];
  return <CalendarFilters topics={topics} />;
};
```

Running them one after the other costs almost nothing here. `search` comes from the URL and resolves straight away, so the only real wait is the database query, the same as before.

**A related bug in the same page: where the `.catch` sits.** The calendar page shares one events query between two components:

```tsx
// app/calendar/page.tsx (before): the catch also swallowed the searchParams rejection
const events = search.then(getCalendarEvents).catch((error): EventRecord[] => {
  console.error("Loading the calendar events failed:", error);
  return [];
});

// (after): the catch covers only the database query
const events = search.then((query) =>
  getCalendarEvents(query).catch((error): EventRecord[] => {
    console.error("Loading the calendar events failed:", error);
    return [];
  }),
);
```

During `next build`, Next.js rejects `searchParams` on purpose once the static shell is finished, to stop dynamic work. In the first version, the `.catch` sits at the end of the whole chain, so it caught that rejection too and logged it as a failure in the build output. In the second, `.catch` is attached only to `getCalendarEvents(query)`, so a real database error still gets the empty-list fallback, and Next.js's own rejection passes through as intended.

**`Promise.all`: pros and cons**

| | |
|---|---|
| ✅ **Faster for independent work** | The total wait is about the slowest promise instead of all of them added up (section 14). |
| ✅ **One `await`, results in order** | `const [a, b] = await Promise.all([...])`. Results come back in input order, whichever finishes first. |
| ❌ **Everything starts at once** | All the calls run immediately. That breaks anything with an order rule, like this one: reading the time before request data. It also breaks a second query that needs the first one's result. |
| ❌ **Fails fast** | It rejects as soon as one promise rejects. You need a `.catch` with a default on each promise, or `Promise.allSettled` (section 14). |
| ❌ **No limit on how many run** | Hundreds of promises means hundreds of requests at the same moment. Batch them, or limit concurrency, for large lists. |
| ❌ **A rejection can be swallowed by the wrong `.catch`** | As in the calendar page: a `.catch` at the end of a chain also catches errors that weren't meant for it. Attach it to the exact call it protects. |

**Rule of thumb:** use `Promise.all` when the calls are truly independent: no shared order, and no call needs another's result. Otherwise `await` them in sequence.

**Interview Q:** *What does "used `new Date()` before accessing request data" mean in Next.js?*

With `cacheComponents`, Next.js prerenders a static shell and has to know whether the current time belongs in it. If a Server Component reads the time before any request data, it can't tell, so it errors. Read request data first, such as `await searchParams` or `await connection()`, or move the time into a Client Component or a cached function.

**Interview Q:** *Does `Promise.all` delay starting the promises until it's called?*

No. The functions are called while the array is being built, so they've already started, and each runs synchronously up to its first `await`. `Promise.all` only waits for promises that are already running. To make one call wait for another, `await` the first before calling the second.

**Interview Q:** *When should you not use `Promise.all`?*

When the calls depend on each other, either through a result (the second needs the first's data) or through an order rule (like reading the time after request data). Also when there are too many calls to run at once, or when one failure shouldn't hide the others' results (use `Promise.allSettled`).

**Interview Q:** *Why does it matter where `.catch()` is attached in a promise chain?*

`.catch()` handles every rejection from the steps before it. At the end of `a.then(b).catch(...)`, it catches failures from `a` as well as `b`. Attach it to the one call you want a fallback for, `a.then((x) => b(x).catch(...))`, so other errors still reach whoever should handle them.

---

## A reusable confirm dialog

### 18. `useConfirmDialog`, `ConfirmDialog` and the button that joins them: logic in a hook, markup in a component

On the My events page, "Delete" (an event you host) and "Cancel spot" (an event you booked) both ask before doing anything. Instead of two copies of the same dialog, the work is split into three pieces:

| Piece | File | Job |
|---|---|---|
| Hook | `hooks/useConfirmDialog.ts` | Logic: open and close, send the request, the pending state, the toast, refresh the page |
| Dialog | `components/my-events/ConfirmDialog.tsx` | Markup only: shows whatever text and handlers it's given |
| Button | `components/my-events/DeleteEventButton.tsx` (and `CancelSpotButton.tsx`) | Joins the two, and supplies the text and the request for its own case |

Data goes both ways: the button gives the hook its **settings** (which request, which messages), and the hook gives back **state and handlers**, which the button passes to the dialog as props.

**The hook: settings in, state and handlers out.** The request is passed as a *function*, not a URL, so the hook doesn't need to know what it's deleting, and nothing is sent until `confirm` calls it. It's a [custom hook](./typescript-react-nextjs-from-Talent-Pipeline-Tracker.md#18-custom-hooks) because it uses other hooks (`useRef`, `useState`, `useRouter`).

```ts
// hooks/useConfirmDialog.ts
type ConfirmAction = {
    request: () => Promise<Response>;
    successMessage: string;
    errorMessage: string;
};

export function useConfirmDialog({ request, successMessage, errorMessage }: ConfirmAction) {
    const router = useRouter();
    const dialogRef = useRef<HTMLDialogElement>(null);
    const [isPending, setIsPending] = useState(false);

    const open = () => dialogRef.current?.showModal();
    const close = () => dialogRef.current?.close();
    // ...
    return { dialogRef, isPending, open, close, confirm, handleBackdropClick };
}
```

`dialogRef` is a ref, not state, because opening the dialog is a call on the DOM element (`showModal()`), not something React renders. `isPending` is state, because it changes what's on screen: the buttons are disabled and the label reads "Deleting...".

**Sending the request.** [`fetch` doesn't reject on a 4xx or 5xx](./typescript-react-nextjs-from-Talent-Pipeline-Tracker.md#14-fetch-does-not-reject-on-http-errors), so `response.ok` is checked by hand. The `catch` only handles a network failure. [`finally`](./typescript-react-nextjs-from-Talent-Pipeline-Tracker.md#13-asyncawait-with-trycatchfinally) resets `isPending` on every path, so the buttons can never stay disabled.

```ts
const confirm = async () => {
    setIsPending(true);
    try {
        const response = await request();
        if (!response.ok) {
            const data = await response.json().catch(() => null); // an error page may not be JSON
            toast.error(data?.message ?? errorMessage);           // the server's message if it sent one
            return;
        }
        close();
        toast.success(successMessage);
        router.refresh(); // re-runs the Server Components, so the deleted row disappears
    } catch {
        toast.error(errorMessage);
    } finally {
        setIsPending(false);
    }
};
```

`router.refresh()` asks the server to render the current page again and merges the result in, without a full reload and without losing client state. The list and the tab counts come from the database, so they update without the client removing the row itself.

**Closing on a backdrop click.** The `<dialog>` fills the screen and the card sits inside it. A click on the card has the card (or something in it) as `e.target`. A click on the dark area lands on the `<dialog>` itself, so `target` and `currentTarget` are the same element.

```ts
const handleBackdropClick = (e: MouseEvent<HTMLDialogElement>) => {
    if (e.target === e.currentTarget && !isPending) close();
};
```

**The dialog: markup only.** It has no state and no hooks. The body text comes in as `children`, typed `ReactNode`, so each caller can pass plain text, a number and JSX together. The native `<dialog>` already handles Esc, keeps focus inside and returns it to the button on close ([native `<dialog>` basics](./react-nextjs-css-from-Magic-Gourd-Portfolio.md#1-native-dialog-with-useref-a-modal-without-a-library)).

```tsx
// components/my-events/ConfirmDialog.tsx (shortened)
type ConfirmDialogProps = {
    dialogRef: RefObject<HTMLDialogElement | null>;
    titleId: string;
    heading: string;
    children: ReactNode;
    keepLabel: string;
    confirmLabel: string;
    pendingLabel: string;
    isPending: boolean;
    onKeep: () => void;
    onConfirm: () => void;
    onBackdropClick: (e: MouseEvent<HTMLDialogElement>) => void;
};

const ConfirmDialog = ({ dialogRef, titleId, heading, children, isPending, onConfirm, ... }: ConfirmDialogProps) => (
    <dialog
        ref={dialogRef}
        aria-labelledby={titleId}
        onClick={onBackdropClick}
        onCancel={(e) => isPending && e.preventDefault()} // Esc can't close it mid-request
        className="... open:flex"
    >
        <div className="...">
            <h2 id={titleId}>{heading}</h2>
            <p>{children}</p>
            <Button variant="secondary" onClick={onKeep} disabled={isPending}>{keepLabel}</Button>
            <Button variant="danger" onClick={onConfirm} disabled={isPending}>
                {isPending ? pendingLabel : confirmLabel}
            </Button>
        </div>
    </dialog>
);
```

- `RefObject<HTMLDialogElement | null>`: in React 19, `useRef<HTMLDialogElement>(null)` returns this type, because the ref is `null` until the element mounts.
- `onCancel` is the `<dialog>`'s event for Esc. Calling `preventDefault()` keeps it open while the request is running.
- `open:flex`: a closed `<dialog>` is `display: none`, so the flex layout that centers the card is applied only while it has the `open` attribute.

**The button: where Server meets Client.** The event row is a Server Component and can't handle a click. Everything that needs the browser is in this one small Client Component, and the row renders it like any other component. That's a "client island".

```tsx
// components/my-events/DeleteEventButton.tsx
"use client";

const DeleteEventButton = ({ slug, title, bookedCount }: DeleteEventButtonProps) => {
    const titleId = useId();
    const { dialogRef, isPending, open, close, confirm, handleBackdropClick } = useConfirmDialog({
        request: () => fetch(`/api/events/${encodeURIComponent(slug)}`, { method: "DELETE" }),
        successMessage: `Deleted "${title}".`,
        errorMessage: "Couldn't delete the event. Please try again.",
    });

    return (
        <>
            <button type="button" onClick={open} aria-haspopup="dialog" aria-label={`Delete ${title}`}>Delete</button>
            <ConfirmDialog
                dialogRef={dialogRef} titleId={titleId} heading={`Delete ${title}?`}
                keepLabel="Keep event" confirmLabel="Delete event" pendingLabel="Deleting..."
                isPending={isPending} onKeep={close} onConfirm={confirm} onBackdropClick={handleBackdropClick}
            >
                {bookedCount} {bookedCount === 1 ? "person" : "people"} booked this event. Deleting it
                removes the event and all its bookings. This can&apos;t be undone.
            </ConfirmDialog>
        </>
    );
};
```

```tsx
// components/my-events/HostedEventRow.tsx (a Server Component)
<DeleteEventButton slug={slug} title={title} bookedCount={bookedCount} />
```

- **Props from a Server to a Client Component must be serializable.** `slug`, `title` and `bookedCount` are a string, a string and a number, so they can be sent to the browser. A function couldn't be passed here, which is why the request is built inside the Client Component.
- **`useId()`** gives each row's dialog its own id for `aria-labelledby`. A hardcoded id would repeat on every row. A random id would differ between the server render and the browser, causing a hydration mismatch, but `useId` gives the same value in both.
- **`encodeURIComponent(slug)`** keeps an unusual character in the slug from breaking the URL.
- `ConfirmDialog.tsx` and `useConfirmDialog.ts` have no `"use client"` of their own. Everything a Client Component imports is client code too.
- `CancelSpotButton` is the same file with a different request (`DELETE /api/bookings/[id]`), heading and text. Adding a third confirm only means writing a third small button.

**Interview Q:** *How do you separate logic from UI in a React component?*

Move state, effects and handlers into a custom hook, and keep the component to markup that receives everything as props. Here the hook owns the request and the pending state, `ConfirmDialog` only renders, and a small component connects them. Each piece can be read and changed without the others.

**Interview Q:** *Why pass the request to the hook as a function instead of a URL?*

The hook stays generic: it doesn't know or care what it's deleting, or which method and headers it uses. Wrapping it in a function also delays it, so nothing is sent until the user confirms.

**Interview Q:** *Does `fetch` throw when the server returns a 404 or 500?*

No. It only rejects on a network failure. A 4xx or 5xx resolves normally with `response.ok` set to `false`, so you have to check it yourself.

**Interview Q:** *What does `router.refresh()` do in the App Router?*

It asks the server to render the current route again and merges the new Server Component output into the page, without a full reload and without losing client state such as input values. It's useful after a change made through an API route, so the page shows fresh data.

**Interview Q:** *Can a Server Component pass an `onClick` handler to a Client Component?*

No. Props crossing from server to client must be serializable, like strings, numbers, plain objects and arrays. Functions can't be sent. The exception is a Server Action, which is passed as a reference to a server endpoint. Otherwise, define the handler inside the Client Component.

**Interview Q:** *Why use `useId` instead of a hardcoded or random id?*

A hardcoded id repeats when the component is rendered more than once, and ids must be unique on the page. A random id like `Math.random()` gives different values on the server and in the browser, which causes a hydration mismatch. `useId` is unique per component instance and the same in both renders.

**Interview Q:** *How do you close a modal when the user clicks the backdrop?*

If the backdrop is the dialog element itself and the content is a child, compare `e.target === e.currentTarget` in the dialog's click handler. They're equal only when the click landed directly on the backdrop, not on the content inside it.

**Interview Q:** *Why put the dialog's body in `children` instead of a `body: string` prop?*

`children` is a `ReactNode`, so the caller can pass text mixed with numbers, conditionals and elements, like "1 person" vs "3 people". A string prop would force the caller to build one string, and couldn't hold elements like a link or bold text.


---

## `notFound()`, `redirect()` and `never`

### 19. The edit event page: functions that return `never`, and how they narrow types

**The main idea.** Only the owner of an upcoming event can open its edit page. The Server Component checks the session and the event, and calls `redirect()` or `notFound()` when a check fails. Both are typed to return `never`:

```ts
// node_modules/next/dist/client/components/not-found.d.ts
export declare function notFound(): never;
```

```tsx
// components/editEvent/EditEventContent.tsx (Server Component: async, reads the session and the database)
const EditEventContent = async ({ slug }: { slug: Promise<string> }) => {
  const [session, eventSlug] = await Promise.all([auth(), slug]);

  const user = session?.user;                       // user: User | undefined
  if (!user?.id) redirect(`/auth/sign-in?next=${encodeURIComponent(`/events/${eventSlug}/edit`)}`);
  // user.id: string from here on

  const event = await getEditableEvent(eventSlug, user);  // EventRecord | null
  if (!event) notFound();
  // event: EventRecord from here on, so no "!" and no "?."

  return <p>$ stackmeet edit {event.slug}</p>;
};
```

**What `never` means for a return type.** The function never returns normally. It doesn't return `undefined`, it doesn't return anything. `notFound()` always **throws** a special error. Next.js catches it higher up and renders the nearest `not-found.tsx`. `redirect()` throws too, and Next.js turns it into a redirect response.

**Why this lets TypeScript narrow.** TypeScript's control-flow analysis knows that no code after a `never` call can run. So inside `if (!event) notFound();`, the "no event" path ends there, and below the `if` only the "event exists" path is left. `event` becomes `EventRecord`, the same as if the `if` had a `return` or a `throw`.

| How `notFound` is typed | `event.slug` after `if (!event) notFound();` |
|---|---|
| `(): never` | ✅ compiles: `event` is `EventRecord` |
| `(): void` | ❌ "`event` is possibly `null`": TypeScript thinks the code may continue |

**A rule worth knowing (checked with TypeScript 5.9):** narrowing from a `never` call only works when the function's **name** has an explicit type: a `function` declaration, a `declare function` in a `.d.ts` file like `notFound`, or a `const` whose variable is annotated. A `: never` written only on an arrow function's return type is not enough.

```ts
function fail(m: string): never { throw new Error(m); }                   // ✅ narrows
const failB: (m: string) => never = (m) => { throw new Error(m); };       // ✅ narrows: the variable is typed
const failA = (m: string): never => { throw new Error(m); };              // ❌ doesn't narrow
const failC = (m: string) => { throw new Error(m); };                     // ❌ doesn't narrow
```

**`return notFound()` or just `notFound()`?** Both work. `never` fits any return type, so `return notFound()` also type-checks (see #14). The `return` is only there for readers who don't know the function throws.

**Pitfall: don't wrap it in `try/catch`.** Because it works by throwing, a `catch` around `notFound()` or `redirect()` catches Next.js's own error, and the 404 or redirect never happens. Call them outside the `try`, or rethrow in the `catch`. (`unstable_rethrow` from `next/navigation` rethrows only Next.js's internal errors.)

```tsx
// ❌ the 404 is swallowed
try {
  const event = await getEditableEvent(slug, user);
  if (!event) notFound();
} catch {
  return <p>Something went wrong</p>;
}
```

**Interview Q:** *What does a return type of `never` mean?*

The function never finishes normally: it always throws, or it loops forever. It doesn't return `undefined`. It doesn't return at all.

**Interview Q:** *Why can you use `event.slug` right after `if (!event) notFound();` without a `!`?*

`notFound()` returns `never`, so TypeScript knows the code stops there when `event` is `null`. Below the `if`, the only path left is the one where `event` exists, so it narrows to `EventRecord`.

**Interview Q:** *How do `notFound()` and `redirect()` work inside a Server Component?*

They throw special errors. Next.js catches them outside your component and renders `not-found.tsx` or sends the redirect. That's why they're typed `never`, and why code after them never runs.

**Interview Q:** *What goes wrong if you call `redirect()` inside a `try` block?*

The `catch` catches the redirect error, so the redirect never happens. Call it outside the `try`, or rethrow the error in the `catch` (Next.js has `unstable_rethrow` for this).

**Interview Q:** *What's the difference between `void` and `never` as a return type?*

`void` means the function returns, but its value shouldn't be used. `never` means it doesn't return at all. Only `never` lets TypeScript narrow the code after the call.
