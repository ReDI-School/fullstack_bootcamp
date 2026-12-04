# **Bonus Toolbox: Next.js Extras (OPTIONAL)**

> ⚠️ **Read this first: this is NOT a milestone.**
>
> - It does **not** build on Milestones 1-5 and there is nothing you *must* do here.
> - There are no checkpoints and no required order. Each chapter stands on its own, so pick what interests you.
> - Some chapters use ideas that were **not taught** in M1-M5 (ISR, Redis, ...).
> - If an example here clashes with your own project, **your project wins**. Adapt the names (`@/lib/db`, `@/models/Tweet`, ...) to what you built.
> - The code targets **Next.js 16** with the **App Router** (Node.js 20.9 or newer). Check your `package.json` if something behaves differently.

## **What is in this toolbox, and what is not**

| Chapter | What you get | Connects to | How strongly |
| :-- | :-- | :-- | :-- |
| 1. Tailwind polish | Reusable components, dark mode, small animations | M2 (your Tailwind UI) | Loose, it extends M2 |
| 2. Server Components & ISR | A public page that is pre-built and refreshed in the background | M3 (your `Tweet` model) | Medium |
| 3. `proxy.ts` up close | The right way to redirect guests, including the classic mistakes | M4 (Layer 2 of the defense) | Strong, it deepens M4 |
| 4. Caching with Redis | Keep the public feed in a cache (advanced, needs an extra service) | M3, M5 | Loose |

**Not in this toolbox:** new features for the Twitter Clone, tests, Docker (see the separate Docker bonus), and third-party auth libraries (the course uses its own JWT login).

## **Where you are coming from**

| Milestone | What you learned |
| :-- | :-- |
| M1 | Next.js setup: App Router, file-based routing, server-side data fetching, a basic tweet feed |
| M2 | UI with Tailwind CSS: styled cards, responsive layout, mobile-first |
| M3 | MongoDB Atlas + Mongoose: schemas, models, the connection helper |
| M4 | Authentication & authorization: bcrypt, JWT in an httpOnly cookie, the three layers of defense |
| M5 | Deployment: `npm run build`, environment variables, Vercel + Atlas |
| **Toolbox** | **Optional extras on top of that** |

---

## **Before you start**

You need your working Twitter Clone from M1-M5. The examples use these names from your project:

- `makeSureDbIsReady()` from `lib/db` (M3)
- the `Tweet` model from `models/Tweet` (M3)
- your JWT helper, e.g. `verifyToken()` (M4)

## **Rendering cheat sheet**

| Strategy | When is the HTML built? | In the App Router |
| :-- | :-- | :-- |
| **SSG** (static) | Once, at build time | The default for pages without request-specific data |
| **SSR** (dynamic) | On every request | The page reads `cookies()` / `headers()`, or sets `export const dynamic = "force-dynamic"` |
| **ISR** | At build time, then re-built in the background after N seconds | `export const revalidate = N` |

---

## **1️⃣ Tailwind polish**

*You need: Tailwind (it comes with `create-next-app`). Check in `package.json` which version you have.*

### **A reusable Button**

Repeating the same long class list everywhere is error-prone. Put it in one component and let it pass through everything a normal `<button>` can do (`onClick`, `type`, `disabled`, ...):

```tsx
// components/Button.tsx
import type { ButtonHTMLAttributes } from "react";

type ButtonProps = ButtonHTMLAttributes<HTMLButtonElement>;

export default function Button({ children, className = "", ...props }: ButtonProps) {
  return (
    <button
      className={`px-4 py-2 rounded font-semibold text-white bg-blue-500 hover:bg-blue-600 active:scale-95 disabled:opacity-50 transition ${className}`}
      {...props}
    >
      {children}
    </button>
  );
}
```

```tsx
<Button onClick={handleTweet}>Tweet</Button>
<Button className="bg-red-500 hover:bg-red-600" onClick={handleDelete}>Delete</Button>
```

### **Dark mode**

Tailwind's `dark:` prefix applies a class only in dark mode. With Tailwind v4, `dark:` follows the user's operating-system setting out of the box:

```tsx
<div className="bg-white text-gray-900 dark:bg-gray-900 dark:text-gray-100">
  <p className="text-gray-500 dark:text-gray-400">Hello, dark mode!</p>
</div>
```

💡 A manual toggle button needs one extra line of configuration. Look up *"Tailwind dark mode toggle"* in the docs for your version.

### **Small animations**

`transition`, `hover:` and `active:` go a long way, for example a like button that pops:

```tsx
<button className="transition-transform duration-150 hover:scale-110 active:scale-125">❤️</button>
```

---

## **2️⃣ Server Components & ISR**

*You need: the `Tweet` model and `makeSureDbIsReady()` from M3.*

Your home page probably depends on who is logged in (liked tweets, cookies), so it has to be rendered per request. A **public** page that looks the same for everybody is different: we can build it once and refresh it in the background. That is **ISR**.

```tsx
// app/explore/page.tsx  (a Server Component: no "use client", no useEffect, no fetch)
import { makeSureDbIsReady } from "@/lib/db";
import { Tweet } from "@/models/Tweet";

// Re-build this page at most once every 30 seconds
export const revalidate = 30;

export default async function ExplorePage() {
  await makeSureDbIsReady();
  const tweets = await Tweet.find({}).sort({ createdAt: -1 }).limit(20).lean();

  return (
    <main className="mx-auto max-w-xl p-4">
      <h1 className="text-2xl font-bold">Explore</h1>
      <p className="text-sm text-gray-500">
        Page generated at {new Date().toLocaleTimeString()}
      </p>
      <ul className="mt-4 space-y-3">
        {tweets.map((tweet) => (
          <li key={String(tweet._id)} className="rounded border p-3">
            {tweet.content}
          </li>
        ))}
      </ul>
    </main>
  );
}
```

Notice that the Server Component talks to the database **directly**. That is fine here, because this code runs on the server and never reaches the browser. The Golden Rule is still intact.

### **Try it: how ISR really behaves**

ISR only runs in a **production build**. In `npm run dev` the page is rendered on every request.

1. Run `npm run build`, then `npm start`, and open `/explore`. Note the "generated at" time.
2. Add a tweet (in your app or in Compass).
3. Reload within 30 seconds: same time, the new tweet is **not** there.
4. Reload after 30 seconds: you still get the **old** page, and Next.js re-builds a fresh one in the background.
5. Reload once more: the new tweet and the new time appear.

The page does not refresh itself every 30 seconds. After the interval, the *next visitor* triggers the re-build. The pattern is called *stale-while-revalidate*.

### **Refresh immediately after a new tweet**

Waiting up to 30 seconds is not great after you post. In the route handler that creates the tweet, tell Next.js that the page is outdated:

```ts
import { revalidatePath } from "next/cache";

// ...after Tweet.create(...)
revalidatePath("/explore");
```

The page is then re-built on the next request.

### **Things to know**

- If the page calls `cookies()` or `headers()`, Next.js renders it per request and `revalidate` no longer applies. That is why ISR is for **shared** content.
- `npm run build` renders the page once, so the build needs `MONGODB_URI` and a reachable database. On Vercel, set your environment variables *before* the build.
- This chapter assumes the default setup. If you enabled `cacheComponents` in `next.config`, ISR works differently; see the Next.js docs.

---

## **3️⃣ `proxy.ts` up close**

*You need: the JWT login from M4.*

In M4, Layer 2 was the **proxy**: it turns guests away from protected *pages* early. In Next.js 16 the file is called `proxy` (it used to be `middleware` in Next.js 15 and earlier). Here it is again, done right:

```ts
// proxy.ts  (project root, next to the app folder)
import { NextResponse } from "next/server";
import type { NextRequest } from "next/server";
import { verifyToken } from "@/lib/auth"; // your helper from M4 (the name may differ)

export async function proxy(request: NextRequest) {
  const token = request.cookies.get("token")?.value; // use your cookie's name
  const user = token ? await verifyToken(token) : null;

  if (!user) {
    return NextResponse.redirect(new URL("/login", request.url));
  }
  return NextResponse.next();
}

// Only run for these pages
export const config = {
  matcher: ["/profile/:path*", "/settings/:path*"],
};
```

### **Three classic mistakes**

1. **No `matcher`.** Then the proxy runs for *every* request, including `/login` itself. A guest is redirected to `/login`, which redirects to `/login`, and so on, forever.
2. **A relative redirect.** `NextResponse.redirect("/login")` fails. Next.js needs an absolute URL, which is why we write `new URL("/login", request.url)`.
3. **Using the old name.** `middleware.ts` still works in Next.js 16 but prints a deprecation warning. New code uses `proxy.ts` and exports a function named `proxy`.

### **Why the route handler still checks the token**

A tempting idea: "The proxy checks the login, so my API handlers don't have to." **Don't do that.**

- The proxy is a convenient first gate, but a *single* check in front of everything is a single point of failure. In 2025 a Next.js vulnerability let attackers skip middleware entirely.
- An API should answer a guest with `401` and JSON, not redirect to a login *page*.
- Only the route handler can check **authorization** ("is this *your* tweet?").

So keep your layers from M4: client guard for UX, proxy for pages, route handler as the real gate.

---

## **4️⃣ Caching with Redis (advanced, optional)**

*You need: a Redis server. Locally, the easiest way is Docker (`docker run -p 6379:6379 redis`). For a deployed app, use a hosted Redis, because `localhost` does not exist on Vercel.*

A cache is a fast storage for answers you already computed. Instead of asking MongoDB on every request for the public feed, ask Redis first.

```bash
npm install ioredis
```

```ts
// lib/redis.ts
import Redis from "ioredis";

// Keep one client alive across hot reloads (same idea as the Mongoose connection)
const globalForRedis = globalThis as unknown as { redis?: Redis };

export const redis =
  globalForRedis.redis ?? new Redis(process.env.REDIS_URL ?? "redis://localhost:6379");

if (process.env.NODE_ENV !== "production") globalForRedis.redis = redis;
```

```ts
// app/api/tweets/route.ts  (GET: the public feed)
import { makeSureDbIsReady } from "@/lib/db";
import { Tweet } from "@/models/Tweet";
import { redis } from "@/lib/redis";

const CACHE_KEY = "tweets:feed";

export async function GET() {
  const cached = await redis.get(CACHE_KEY);
  if (cached) {
    return new Response(cached, {
      headers: { "Content-Type": "application/json", "X-Cache": "HIT" },
    });
  }

  await makeSureDbIsReady();
  const tweets = await Tweet.find({}).sort({ createdAt: -1 }).limit(50);
  const json = JSON.stringify(tweets);

  await redis.set(CACHE_KEY, json, "EX", 60); // keep for 60 seconds
  return new Response(json, {
    headers: { "Content-Type": "application/json", "X-Cache": "MISS" },
  });
}
```

Open the route twice in the browser and look at the `X-Cache` response header: first `MISS`, then `HIT`.

### **Rules for caching**

- **Delete the cache when the data changes.** In your `POST` (and `DELETE`) handler, add `await redis.del("tweets:feed")`. Otherwise a new tweet is invisible for up to 60 seconds.
- **Only cache what is the same for everyone.** If your response contains per-user data (for example "liked by me"), never store it under one shared key.
- **Redis is one more thing that can break.** It must run, be reachable and be secured. For small apps, ISR (chapter 2) is usually enough.

---

## **What is next?**

Ideas if you want to keep going on your own: pagination or infinite scroll for the feed, user profile pages, rate-limiting the login route, automated tests (for example Playwright), and running the whole app in Docker.

Congratulations on finishing the course!
