# Interview Notes: Issues and Fixes

> **Source:** project, StackMeet, a developer events app (November 2026): Next.js 16, React 19, TypeScript, Mongoose 8, Auth.js v5. Real bugs from it, with how I found the cause and fixed it. Snippets are shortened where needed.
> **Builds on:** nothing. These are my first issue notes.
> For each issue: what happened, why, the fix, and likely interview questions.
> Other notes from this project: [Next.js rendering and config](../frontend/project-stackmeet.md), [Next.js API and server code](../backend/project-stackmeet.md), [Authentication and authorization](../auth/project-stackmeet.md) and [MongoDB and Mongoose](../databases/project-stackmeet-mongodb.md).

## Contents

1. [The page hangs after signing in from Create event: a redirect loop in the client router](#1-the-page-hangs-after-signing-in-from-create-event-a-redirect-loop-in-the-client-router)

---

### 1. The page hangs after signing in from Create event: a redirect loop in the client router

**What happened.** A signed-out user clicks **Create event**, is sent to the sign-in page, and signs in. The page then stops responding, and the browser console says:

```text
Throttling navigation to prevent the browser from hanging.
Command line switch --disable-ipc-flooding-protection can be used to bypass the protection
```

The browser was changing pages so fast that it stepped in. Measured in a test browser: **372 navigations in 8 seconds**, but only **one** request to the server. So the loop ran inside the client, not between the browser and the server.

**The pieces involved.** Two pages each send the user to the other one:

```ts
// proxy.ts: runs before protected pages. Signed out → sign-in, then come back.
export default auth((req) => {
  if (req.auth) return NextResponse.next();
  const signIn = new URL("/auth/sign-in", req.url);
  signIn.searchParams.set("next", req.nextUrl.pathname); // e.g. /events/create
  return NextResponse.redirect(signIn);
});

// app/auth/sign-in/page.tsx: a signed-in user doesn't need the form, so go to `next`.
const session = await auth();
if (session?.user) redirect(nextPath); // → /events/create
```

And after a successful sign-in, the form moved on with the client router:

```ts
// hooks/useAuthForm.ts (before)
const result = await signIn("credentials", { email, password, redirect: false });
if (result.error) { /* show the error */ return; }
router.push(nextPath); // /events/create
router.refresh();
```

**Why it looped.**

1. Signed out, the click on **Create event** is a client-side navigation: the router fetches `/events/create` as a Server Components payload. The proxy answers with a **307 redirect to sign-in**, and the router **keeps that result** for `/events/create` in its client cache.
2. After signing in, `router.push("/events/create")` **reuses the cached result** instead of asking the server again, so it goes straight back to sign-in.
3. `router.refresh()` fetches the sign-in page once. The server now sees the session and redirects to `/events/create`, which comes from the cache again (step 2).

Each page was right on its own. The bug was the client cache holding an answer ("go to sign-in") that stopped being true the moment the user signed in.

**What didn't work: calling `router.refresh()` first.** `router.refresh()` re-fetches the current route, but it didn't drop the cached redirect for `/events/create`: still 355 navigations.

```ts
router.refresh();
router.push(nextPath); // still loops
```

**The fix: a full page load after signing in.**

```ts
// hooks/useAuthForm.ts (after)
if (result.error) {
  toast.error("Invalid email or password.");
  setIsSubmitting(false);
  return;
}
// A full page load, not router.push: the router may still hold the signed-out
// redirect for nextPath (e.g. /events/create → sign-in), and reusing it loops forever.
// The button stays disabled while the next page loads.
window.location.assign(nextPath);
```

`window.location.assign` asks the server for a fresh HTML page, so nothing from the signed-out client cache is used. The proxy and the page now both see the new session cookie and render the form. Result: one request, no loop.

**Trade-offs**

| | |
|---|---|
| ✅ **Can't reuse stale state** | Every cache in the browser starts fresh, so the header, the protected pages and any cached redirects all match the new session. |
| ✅ **Simple and reliable** | No dependence on how the router cache is invalidated in a given Next.js version. |
| ❌ **A full reload** | Slower than a client-side navigation, and JavaScript runs again. Acceptable here, because signing in changes what almost every page shows. |
| ❌ **In-memory state is lost** | A toast shown just before `assign` disappears with the old page. A "Welcome back" message has to be saved first (for example in `sessionStorage`) and shown after the next page loads. |

**How I found it.** I reproduced it in a script-driven browser (Playwright): sign out, click Create event, sign in, then count navigations and requests. Many navigations with a single request pointed at the client cache rather than the server. Then I tried the cheapest fix first (refresh before push), measured again, and moved to the full page load when it still looped.

**Interview Q:** *A user gets stuck in a redirect loop after logging in. How would you debug it?*

Reproduce it, then watch both the navigations and the network requests. If the server sees many requests, the loop is between two server redirects, so check each redirect's condition (for example, one page checks `session.user` and the other `session.user.id`). If the browser navigates many times with almost no requests, the loop is in the client, usually a router cache serving an old redirect. Fix it by making sure the navigation after login gets fresh data, for example with a full page load.

**Interview Q:** *Why can `router.push()` show stale data after a login in the Next.js App Router?*

The App Router keeps a client cache of route payloads it has already fetched, so it can navigate instantly. A route fetched while signed out, including a redirect to the login page, can be reused after the user signs in. `router.refresh()` re-fetches the current route, but it doesn't guarantee other cached routes are dropped. After an auth change, a full page load (`window.location.assign`) or a server-side redirect avoids the stale cache.

**Interview Q:** *When would you choose `window.location.assign` over `router.push` in Next.js?*

When the whole page needs to start fresh: after signing in or out, or when cached client state could be wrong. `router.push` is faster and keeps client state, so it's the default for normal navigation. `window.location.assign` costs a full reload, but it guarantees the server renders the next page from the current cookies.
