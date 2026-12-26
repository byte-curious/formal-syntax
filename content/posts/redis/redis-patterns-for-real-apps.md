---
title: "Redis Patterns for Real Apps: Sessions, Locks, and APIs That Survive Retries"
date: 2026-12-23
slug: "redis-patterns-for-real-apps"
description: "Go beyond caching. Build sessions, distributed locks, idempotent APIs, a sliding-window rate limiter, and Lua scripts with Redis and Node.js, with runnable code."
tags: ["redis", "nodejs", "express", "backend", "sessions", "distributed-locks", "idempotency", "rate-limiting", "lua"]
categories: ["Backend", "Redis"]
---

In my [last post](https://formal-syntax.pages.dev/posts/redis/redis/) we got our hands dirty with Redis: we ran it in Docker, played with its data types, and built a cache, a rate limiter, and a leaderboard. If you've never touched Redis, that post is a gentle place to start. If you're already comfortable with `SET`, `GET`, and `EXPIRE`, you can skip straight in here.

Because caching is only the opening act.

The first time you put Redis into a real project, you use it as a cache and feel like a genius. The second time, something less glamorous shows up: users who stay logged in across three servers, two workers grabbing the same job, a customer who double-clicks "Pay" and gets charged twice. These aren't Redis problems. They're **backend problems**, and Redis happens to be a really good tool for them.

So in this post we'll build the patterns you'll actually reuse:

1. **Sessions:** remembering who is logged in, on any server.
2. **Distributed locks:** a "do not disturb" sign that works across multiple servers.
3. **Idempotency keys:** making sure a repeated request (like that double-click) only counts once.
4. **A sliding-window rate limiter:** the fairer, smarter upgrade of the fixed-window one.
5. **Pipelining and Lua scripts:** doing more per trip to Redis, safely.

![Overview of the patterns we will build](/images/redis/redis-patterns/patterns-overview.svg)

Every request in our demo API walks through these steps, and each step keeps its own small piece of data in Redis. By the end, you'll have a mini toolkit you can copy into your own projects.

## Setup

You'll need **Docker** (a tool that runs software in isolated boxes called containers) and **Node.js 18 or newer**. If you followed the last post and your `redis-demo` container still exists, just run `docker start redis-demo` and carry on. Otherwise:

```bash
docker run -d --name redis-demo -p 6379:6379 redis:7
```

Then create the project:

```bash
mkdir redis-patterns && cd redis-patterns
npm init -y
npm pkg set type=module
npm install express ioredis
```

- **Express** is a minimal web framework for Node.js (the toolkit for building an API).
- **ioredis** is a client library (code that lets your app talk to a Redis server).
- `type=module` lets us write modern `import` statements.

One note: this post uses **Express 5**, which is what `npm install express` gives you today. Express 5 passes errors from `async` routes to the error handler for you. Express 4 doesn't, so one failed Redis call could crash your server.

Two small files to start with. First, the Redis connection, `redis.js`:

```js
import Redis from "ioredis";

// No arguments = connect to 127.0.0.1:6379, where our Docker container listens.
export const redis = new Redis();

redis.on("error", (err) => console.error("Redis error:", err.message));
```

Then a bare-bones `server.js` that we'll grow section by section:

```js
import express from "express";
import { redis } from "./redis.js";

const app = express();
app.use(express.json()); // lets us read JSON sent in request bodies

app.get("/health", async (req, res) => {
  const pong = await redis.ping(); // we met PING in redis-cli, remember?
  res.json({ status: "ok", redis: pong });
});

app.listen(3000, () => console.log("API running on http://localhost:3000"));
```

Run it and test:

```bash
node server.js
curl localhost:3000/health
# {"status":"ok","redis":"PONG"}
```

If you see `PONG`, you're set. Everything from here on is just adding pieces.

## Pattern 1: Sessions

Here's a fun fact about the web: **HTTP is stateless** (every request arrives like a stranger at the door, and the server has no memory of the previous one). You log in, click a link, and as far as the server knows, you're a brand new person.

The fix is a **session** (a small record on the server that says "this visitor is Ada, and she's logged in"). The flow looks like this:

![How a session works](/images/redis/redis-patterns/session-flow.svg)

1. You log in. The server creates a long random **session ID** and saves your details in Redis under it.
2. The server hands the ID to your browser inside a **cookie** (a tiny piece of data the browser automatically sends back with every request).
3. On every later request, the server reads the ID from the cookie, looks it up in Redis, and knows who you are.

The cookie holds **only the ID**, never your actual data. The data stays safely on the server.

### Why Redis for this?

You could keep sessions in your server's own memory, and for one server on your laptop that works fine. In the real world it falls apart:

- **Multiple servers:** with a **load balancer** (a traffic cop that spreads requests across several servers), your login request might hit server A and your next click hit server B. Server B has never heard of you. A shared Redis fixes that.
- **Restarts:** deploy a new version and everyone gets logged out. Redis keeps running, so sessions survive.
- **Auto-logout:** sessions need to expire. You already know the tool for that: TTL.
- **Speed:** every request checks the session, so the lookup must be fast. That's Redis's whole thing.

### The design

- **Key:** `session:{id}`, for example `session:9f2c...`
- **Type:** a **hash** (Section 3 of the last post: one key, several fields)
- **Fields:** `userId`, `name`, `role`, `createdAt`
- **Expiry:** 30 minutes, reset on every request. This is called a **sliding expiry** (the timer restarts each time you're active, so busy users stay logged in and idle ones get kicked out).

### The code

First, one more package for reading cookies:

```bash
npm install cookie-parser
```

Create `sessions.js`:

```js
import crypto from "node:crypto";
import { redis } from "./redis.js";

export const SESSION_TTL_SECONDS = 60 * 30; // 30 minutes of inactivity

const sessionKey = (id) => `session:${id}`;

export async function createSession(user) {
  // 32 random bytes = 64 hex characters. Impossible to guess.
  const id = crypto.randomBytes(32).toString("hex");
  const key = sessionKey(id);

  await redis
    .multi() // bundle the commands so they run together
    .hset(key, {
      userId: user.id,
      name: user.name,
      role: user.role,
      createdAt: Date.now(),
    })
    .expire(key, SESSION_TTL_SECONDS)
    .exec();

  return id;
}

export async function getSession(id) {
  // Reject junk before it ever reaches Redis
  if (!/^[a-f0-9]{64}$/.test(id)) return null;

  const key = sessionKey(id);
  const data = await redis.hgetall(key);

  // HGETALL on a missing key returns an empty object, not null
  if (!data.userId) return null;

  await redis.expire(key, SESSION_TTL_SECONDS); // sliding expiry
  return data;
}

export async function destroySession(id) {
  if (!/^[a-f0-9]{64}$/.test(id)) return;
  await redis.del(sessionKey(id));
}
```

A few things worth pointing out:

- `crypto.randomBytes` comes from Node's built-in security module. Never build session IDs with `Math.random()`. It's predictable, and a predictable ID means someone can log in as you.
- `HSET` and `EXPIRE` sit inside `MULTI` for the same reason as in the rate limiter: if the server crashed between them, you'd have a session that never expires.
- Every `getSession` call refreshes the TTL. That's the whole sliding expiry, one line.
- The regex check means a garbage cookie like `sid=*` never creates strange keys in Redis.

Now the middleware (a function that runs before your route and can stop the request). Create `auth.js`:

```js
import { getSession } from "./sessions.js";

export async function requireAuth(req, res, next) {
  const sid = req.cookies.sid;
  if (!sid) {
    return res.status(401).json({ error: "Not logged in" });
  }

  const session = await getSession(sid);
  if (!session) {
    res.clearCookie("sid");
    return res.status(401).json({ error: "Session expired or invalid" });
  }

  req.session = { id: sid, ...session }; // available to every route after this
  next();
}
```

And the routes. Add these to `server.js`:

```js
import cookieParser from "cookie-parser";
import { createSession, destroySession } from "./sessions.js";
import { requireAuth } from "./auth.js";

app.use(cookieParser()); // put this right after express.json()

// A pretend user table. A real app uses a database and HASHED passwords.
const users = {
  "ada@example.com": { id: "1", name: "Ada", role: "admin", password: "secret123" },
  "linus@example.com": { id: "2", name: "Linus", role: "member", password: "hunter2" },
};

app.post("/login", async (req, res) => {
  const { email, password } = req.body ?? {};
  const user = users[email];

  if (!user || user.password !== password) {
    return res.status(401).json({ error: "Wrong email or password" });
  }

  const sid = await createSession(user);

  res.cookie("sid", sid, {
    httpOnly: true,   // JavaScript in the page can't read this cookie
    sameSite: "lax",  // not sent along with most cross-site requests
    secure: process.env.NODE_ENV === "production", // HTTPS only in production
  });
  res.json({ message: `Welcome back, ${user.name}` });
});

app.get("/profile", requireAuth, (req, res) => {
  const { name, role } = req.session;
  res.json({ name, role });
});

app.post("/logout", requireAuth, async (req, res) => {
  await destroySession(req.session.id);
  res.clearCookie("sid");
  res.json({ message: "Logged out" });
});
```

Yes, the demo stores a plain-text password. That's strictly for this tutorial. In a real app, hash passwords with **bcrypt** or **argon2** (algorithms that scramble a password so even you can't read it back) and never store them as typed.

### Try it

Restart the server. We'll use `curl` with a **cookie jar** (a file where curl keeps cookies between calls, like a tiny browser):

```bash
# Not logged in yet
curl -s localhost:3000/profile
# {"error":"Not logged in"}

# Log in and save the cookie
curl -s -c cookies.txt -X POST localhost:3000/login \
  -H "Content-Type: application/json" \
  -d '{"email":"ada@example.com","password":"secret123"}'
# {"message":"Welcome back, Ada"}

# Now send the cookie back
curl -s -b cookies.txt localhost:3000/profile
# {"name":"Ada","role":"admin"}
```

Now peek inside Redis. We use `SCAN` instead of `KEYS` this time, because we've learned our lesson:

```
127.0.0.1:6379> SCAN 0 MATCH session:*
1) "0"
2) 1) "session:9f2c4b...e81a"
127.0.0.1:6379> HGETALL session:9f2c4b...e81a
1) "userId"
2) "1"
3) "name"
4) "Ada"
5) "role"
6) "admin"
7) "createdAt"
8) "1766500000000"
127.0.0.1:6379> TTL session:9f2c4b...e81a
(integer) 1786
```

Copy your real key from the `SCAN` output. Call `/profile` again and check `TTL` once more: it jumps back to `1800`. That's the sliding expiry at work.

Finally, log out and confirm the door is closed:

```bash
curl -s -b cookies.txt -X POST localhost:3000/logout
# {"message":"Logged out"}

curl -s -b cookies.txt localhost:3000/profile
# {"error":"Not logged in"}
```

### Bonus: "Log out everywhere"

Real apps let users kill all their sessions at once ("I lost my phone"). To do that, we need to know every session a user owns. A **set** is perfect for that: one set per user, holding their session IDs.

In `createSession`, add one line inside the `multi()` chain:

```js
    .sadd(`user:${user.id}:sessions`, id) // remember this session for this user
```

Then add this function to `sessions.js`:

```js
export async function destroyAllSessions(userId) {
  const setKey = `user:${userId}:sessions`;
  const ids = await redis.smembers(setKey);

  const tx = redis.multi();
  ids.forEach((id) => tx.del(sessionKey(id)));
  tx.del(setKey);
  await tx.exec();
}
```

Some IDs in that set may belong to sessions that already expired. That's fine, because deleting a key that doesn't exist does nothing. (In a real app you'd also give the set itself a long TTL so it doesn't hang around forever.)

### Security checklist

Sessions are only as safe as the way you set them up. Before shipping:

- **Random IDs from `crypto`**, never from `Math.random()`.
- **`httpOnly`** cookies, so a script injected into your page (an attack called **XSS**, cross-site scripting) can't steal the ID.
- **`sameSite`** cookies, which help block **CSRF** (an attack where another website tricks your browser into sending requests as you).
- **`secure`** cookies in production, so the ID never travels over plain HTTP.
- **Hashed passwords**, always.
- Consider an **absolute lifetime**, too. We stored `createdAt`, so you can force a re-login after, say, 7 days, even for active users.

### Sessions vs JWT: a quick word

You'll hear about **JWT** (JSON Web Token, a signed token that holds the user's data inside itself, so the server doesn't need to look anything up). It's popular, but it has a catch: once you hand one out, you can't easily cancel it before it expires. With Redis sessions, logging someone out or banning them is just a `DEL`. The price is one fast lookup per request, and for most apps that's a bargain.

Sessions done. Now let's make sure two servers don't try to do the same job at the same time.

## Pattern 2: Distributed locks

Picture a single-person toilet with no lock on the door. It works great until two people arrive at the same time. Now imagine the toilet is a **report that must only be generated once**, and the two people are two of your servers.

That's the problem a **distributed lock** solves. It's a "do not disturb" sign that lives in Redis, so every server can see it, no matter which machine put it up.

### When do you actually need one?

Whenever two workers must not do the same thing at the same time:

- Generating a report, invoice, or email digest that should run **once**
- Running a scheduled task (a **cron job**, a task that runs at set times) on several servers, where only one should win
- Updating something where "read, think, write back" could overlap with another worker doing the same

And when you *don't* need one: if a single atomic command does the job (`INCR`, `ZINCRBY`, `SET NX`), use that. If your database can enforce the rule (a **unique constraint**, meaning the database refuses duplicates), use that too. Locks are for the cases those can't cover.

![How a lock works across two servers](/images/redis/redis-patterns/lock-lifecycle.svg)

### Building the lock, one honest step at a time

**Attempt 1: check, then set.** The obvious way:

```js
//  Don't do this
const taken = await redis.get("lock:report:42");
if (!taken) {
  await redis.set("lock:report:42", "locked");
  // ...do the work
}
```

You've seen this movie before. Two servers both run `GET`, both see nothing, both run `SET`, and both think they own the lock. That's a **race condition** (a bug where the result depends on who happens to be faster). The check and the set must be **one atomic step**.

**Attempt 2: `SET ... NX`.** `NX` means "only set if the key does **N**ot e**X**ist". Check and set become one command:

```
127.0.0.1:6379> SET lock:report:42 "tokenA" NX
OK
127.0.0.1:6379> SET lock:report:42 "tokenB" NX
(nil)
```

The first caller gets `OK`, and everyone after gets `(nil)`. That's our lock. But there's a trap: if server A crashes while holding it, the lock stays forever and the report can never be generated again.

**Attempt 3: add an expiry.** `PX` sets the expiry in **milliseconds** (thousandths of a second). Now a crashed owner can't block the world:

```
127.0.0.1:6379> SET lock:report:42 "tokenA" NX PX 10000
OK
```

This is a **lease** (a lock that comes with a built-in time limit, like a library book you must return). Ten seconds from now, Redis deletes the key by itself.

**Attempt 4: release it safely.** Now the sneaky one. Here's the nightmare:

1. A takes the lock (10 second lease) and starts working.
2. A is slow. The 10 seconds pass and the lock expires.
3. B takes the lock and starts working.
4. A finally finishes and runs `DEL lock:report:42`... which deletes **B's lock**.
5. C walks in, takes the lock, and now B and C are both working.

The fix is a **token**: a unique random value that proves who owns the lock. Notice we've been writing `"tokenA"` as the value this whole time. On release, we only delete if the stored token matches ours. But "check, then delete" is again two steps, which means again a race. So we need Redis to do both in one atomic go, and that's a job for a Lua script.

### A tiny taste of Lua

**Lua** is a small, lightweight scripting language, and Redis has one built in. You hand Redis a short script, Redis runs it, and **nothing else can run in the middle of it** (same single-thread guarantee from the last post). In Pattern 5 we'll dig deeper, but this one is short enough to read right now:

```lua
if redis.call("GET", KEYS[1]) == ARGV[1] then
  return redis.call("DEL", KEYS[1])
else
  return 0
end
```

In plain English: "If the lock's value equals my token, delete it. Otherwise do nothing." `KEYS` holds the key names we pass in, and `ARGV` holds extra values (our token).

### The code

Create `locks.js`:

```js
import { randomUUID } from "node:crypto";
import { redis } from "./redis.js";

// Teach ioredis our Lua script as a custom command called releaseLock
redis.defineCommand("releaseLock", {
  numberOfKeys: 1,
  lua: `
    if redis.call("GET", KEYS[1]) == ARGV[1] then
      return redis.call("DEL", KEYS[1])
    else
      return 0
    end
  `,
});

const lockKey = (resource) => `lock:${resource}`;

export async function acquireLock(resource, ttlMs) {
  const token = randomUUID(); // proves "I am the owner"
  const result = await redis.set(lockKey(resource), token, "PX", ttlMs, "NX");
  return result === "OK" ? token : null; // null = someone else has it
}

export async function releaseLock(resource, token) {
  const deleted = await redis.releaseLock(lockKey(resource), token);
  return deleted === 1; // false = our lease already expired (or was taken over)
}

// The convenient way: run a function while holding the lock
export async function withLock(resource, ttlMs, fn) {
  const token = await acquireLock(resource, ttlMs);
  if (!token) return { acquired: false };

  try {
    const value = await fn();
    return { acquired: true, value };
  } finally {
    // finally = runs even if fn() throws, so we never leave a lock behind
    await releaseLock(resource, token);
  }
}
```

Three details worth noticing:

- `randomUUID()` gives a unique token every time, so two lock holders can never have the same one.
- `try / finally` guarantees we release the lock even when the work crashes.
- `releaseLock` returns `false` when the lease already expired. That's useful information: it means the job ran longer than we planned.

### Using it

Let's pretend report generation takes 3 seconds. Add this to `server.js`:

```js
import { withLock } from "./locks.js";

const sleep = (ms) => new Promise((resolve) => setTimeout(resolve, ms));

app.post("/reports/:id/generate", requireAuth, async (req, res) => {
  const { id } = req.params;

  const result = await withLock(`report:${id}`, 10_000, async () => {
    await sleep(3000); // pretend this is a heavy query + PDF creation
    return { reportId: id, generatedAt: new Date().toISOString() };
  });

  if (!result.acquired) {
    return res
      .status(409) // 409 Conflict: "someone is already doing this"
      .json({ error: `Report ${id} is already being generated` });
  }

  res.json({ status: "done", ...result.value });
});
```

The lease is 10 seconds and the job takes 3, which leaves a comfortable safety margin.

### Try it

Make sure you're still logged in (the `cookies.txt` file from Pattern 1), then fire two requests at the same moment. The `&` runs a command in the background, and `wait` pauses until both finish:

```bash
curl -s -b cookies.txt -X POST localhost:3000/reports/42/generate &
curl -s -b cookies.txt -X POST localhost:3000/reports/42/generate &
wait
```

```
{"error":"Report 42 is already being generated"}
{"status":"done","reportId":"42","generatedAt":"2026-12-23T18:04:11.532Z"}
```

The loser gets its answer immediately. The winner finishes 3 seconds later. Your order may differ, since the two requests really are racing.

While one is running, quickly peek inside Redis from another terminal:

```
127.0.0.1:6379> GET lock:report:42
"3f6c1b2e-8d1a-4b57-9c0e-5a2f7d9e4c11"
127.0.0.1:6379> PTTL lock:report:42
(integer) 7140
```

`PTTL` is the millisecond version of `TTL`. About 7 seconds of lease left. A few seconds later, the key is gone.

**Want proof it's truly distributed?** Change the last line of `server.js` to `app.listen(process.env.PORT || 3000, ...)`, start a second copy with `PORT=3001 node server.js`, and send one request to each port. The second one still gets a 409, because the lock lives in Redis, not inside either server.

### Waiting instead of giving up

Sometimes a 409 is the right answer. Other times you'd rather wait your turn. Here's a small helper that retries a few times:

```js
export async function acquireLockWithRetry(resource, ttlMs, { retries = 10, delayMs = 200 } = {}) {
  for (let attempt = 0; attempt <= retries; attempt++) {
    const token = await acquireLock(resource, ttlMs);
    if (token) return token;

    // Wait a little, plus a random bit so waiting servers don't all retry in sync
    await new Promise((r) => setTimeout(r, delayMs + Math.random() * 100));
  }
  return null; // gave up
}
```

The random bit is called **jitter** (a small random delay). Without it, five waiting servers wake up at the exact same moment and fight again, like people who all stand up when the train arrives.

### The honest limits

Locks look simple and they're quietly one of the trickiest things in backend work. Know where the edges are:

- **If the work outlasts the lease**, two workers can overlap, exactly like the nightmare above (the token only saves you from deleting someone else's lock, not from the overlap itself). Pick a lease comfortably longer than your slowest run. For long jobs, **renew** the lease while working (extend the expiry on a timer).
- **If the work is critical** (like moving money), a lock alone isn't enough. Make the operation safe on its own, with a database constraint or a **fencing token** (a number that increases with every lock grant, so the resource can reject writes from an older holder). Fencing tokens deserve a post of their own, but the next pattern attacks a close cousin of the same problem: the same work being triggered twice.
- **Single Redis assumption:** our lock lives on one Redis server. If that server dies and a copy takes over before the lock was copied, two clients could hold the lock. For stronger guarantees there's an algorithm called **Redlock** (taking the lock on several independent Redis servers and requiring a majority). Libraries like `redlock` for Node implement it. Smart people still argue about when it's safe, so for money-level correctness, lean on your database too.

For "don't generate this report twice" and "only one server runs this cron job", though, the simple lock we built is exactly right.

Locks stop two workers from stepping on each other. But what about the *same* request arriving twice? That's next.

## Pattern 3: Idempotency keys

A lock stops two workers from running over each other *right now*. But it can't help with this: a customer taps **Pay**, the screen freezes, they tap again, and their phone also quietly retries in the background. Now there are three payment requests, spread over a few seconds, and by the time the third one arrives the first lock is long gone. Your customer just bought one hoodie three times. Congratulations, you've invented a very expensive hoodie.

The fix has an intimidating name: **idempotency** (an operation is idempotent when doing it many times has the same effect as doing it once, like pressing an elevator button five times). Some requests already behave this way. Reading a page, or setting a profile name to "Ada", can be repeated safely. But a `POST /payments` creates something new every time, so we have to *make* it safe.

### The idea

1. The client creates a unique **idempotency key** (a random ID like `order-1001-pay`) for **one user action**, and sends it in a **header** (extra information attached to a request, outside the main data). It reuses the *same* key for every retry of that action.
2. The server tries to claim that key in Redis. If it's the first to claim it, it does the work and **saves the response**.
3. If the same key shows up again, the server doesn't do the work again. It just **replays** (sends back again) the saved response.

![Idempotency flow](/images/redis/redis-patterns/idempotency-flow.svg)

The claiming step is the same trick as our lock: `SET ... NX`, one atomic command. Whoever wins does the work, and everyone else gets a polite answer instead.

### Three details that matter

- **Scope the key to the user.** We store it as `idem:{userId}:{clientKey}`, so one customer can never replay someone else's response by guessing a key.
- **Store a fingerprint.** A **fingerprint** is a short hash (a scrambled, fixed-length summary) of the request: method, URL, and body. If someone reuses a key with a *different* request ("pay 499" and then "pay 9999" under the same key), that's a bug or an attack, and we answer with `422` instead of replaying the wrong thing.
- **Two timers.** While a request is running, the key lives for just 60 seconds (a **processing lease**, like in the lock section). If the server crashes mid-way, the key frees itself and the client can retry. Once the response is saved, we keep it for 24 hours.

### The code

Create `idempotency.js`:

```js
import crypto from "node:crypto";
import { redis } from "./redis.js";

const PROCESSING_TTL_SECONDS = 60;       // how long a request may run before we assume it died
const RESULT_TTL_SECONDS = 60 * 60 * 24; // how long we remember finished results (24h)

export async function idempotency(req, res, next) {
  const clientKey = req.get("Idempotency-Key");

  if (!clientKey || !/^[\w-]{8,64}$/.test(clientKey)) {
    return res.status(400).json({
      error: "Send an Idempotency-Key header (8-64 letters, digits, - or _)",
    });
  }

  // Scoped to the logged-in user (req.session comes from our Pattern 1 middleware)
  const key = `idem:${req.session.userId}:${clientKey}`;

  const fingerprint = crypto
    .createHash("sha256")
    .update(`${req.method} ${req.originalUrl} ${JSON.stringify(req.body ?? {})}`)
    .digest("hex");

  // Try to claim the key. Only ONE request in the world can win this.
  const claimed = await redis.set(
    key,
    JSON.stringify({ status: "processing", fingerprint }),
    "EX", PROCESSING_TTL_SECONDS,
    "NX"
  );

  if (claimed !== "OK") {
    // Someone already claimed it. Let's see what state it's in.
    const raw = await redis.get(key);

    if (!raw) {
      // Expired in the tiny gap between our two commands. Ask the client to retry.
      res.set("Retry-After", "1");
      return res.status(409).json({ error: "Please retry" });
    }

    const saved = JSON.parse(raw);

    if (saved.fingerprint !== fingerprint) {
      return res.status(422).json({
        error: "This Idempotency-Key was already used with a different request",
      });
    }

    if (saved.status === "processing") {
      res.set("Retry-After", "1");
      return res.status(409).json({
        error: "A request with this key is still being processed",
      });
    }

    // Finished before: replay the exact same response
    res.set("Idempotent-Replay", "true");
    return res.status(saved.statusCode).json(saved.body);
  }

  // We won the claim, so we run the handler. We just need to catch its response.
  const sendJson = res.json.bind(res);

  res.json = (body) => {
    const finish =
      res.statusCode >= 500
        ? redis.del(key) // server error: forget the key so the client can try again
        : redis.set(
            key,
            JSON.stringify({ status: "done", fingerprint, statusCode: res.statusCode, body }),
            "EX", RESULT_TTL_SECONDS
          );

    finish
      .catch((err) => console.error("Idempotency save failed:", err.message))
      .finally(() => sendJson(body)); // send only after saving
    return res;
  };

  next();
}
```

What's happening in the second half: we replace `res.json` with our own version (a trick called **wrapping**, where we add a step around an existing function). Before the response goes out, we save it to Redis. A `5xx` error (the server's fault) deletes the key instead, because a failed attempt shouldn't be locked in as "the answer".

Now a demo route. Add it to `server.js`:

```js
import { idempotency } from "./idempotency.js";

app.post("/payments", requireAuth, idempotency, async (req, res) => {
  try {
    const { amount } = req.body ?? {};
    if (!Number.isFinite(amount) || amount <= 0) {
      return res.status(400).json({ error: "amount must be a positive number" });
    }

    await sleep(2000); // pretend we're talking to a payment provider

    // INCR stands in for "actually charge the card". It counts every real charge.
    const chargeNo = await redis.incr("demo:charges");
    res.status(201).json({ chargeId: `ch_${chargeNo}`, amount, status: "succeeded" });
  } catch (err) {
    console.error(err);
    res.status(500).json({ error: "Payment failed" });
  }
});
```

Order matters: `requireAuth` runs first (so `req.session` exists), then `idempotency`, then the handler.

### Try it

Use your `cookies.txt` from Pattern 1. If your session expired, log in again. First, the double-tap. Two identical requests at the same moment:

```bash
curl -s -b cookies.txt -X POST localhost:3000/payments \
  -H "Content-Type: application/json" -H "Idempotency-Key: order-1001-pay" \
  -d '{"amount": 499}' &
curl -s -b cookies.txt -X POST localhost:3000/payments \
  -H "Content-Type: application/json" -H "Idempotency-Key: order-1001-pay" \
  -d '{"amount": 499}' &
wait
```

```
{"error":"A request with this key is still being processed"}
{"chargeId":"ch_1","amount":499,"status":"succeeded"}
```

One request charged the card, and the other was turned away. Now the **retry** that arrives after the first one finished. Same key, same body:

```bash
curl -si -b cookies.txt -X POST localhost:3000/payments \
  -H "Content-Type: application/json" -H "Idempotency-Key: order-1001-pay" \
  -d '{"amount": 499}'
```

```
HTTP/1.1 201 Created
Idempotent-Replay: true
...
{"chargeId":"ch_1","amount":499,"status":"succeeded"}
```

It came back instantly (no 2 second wait) with the **same** `ch_1`. Check how many times we really charged:

```
127.0.0.1:6379> GET demo:charges
"1"
```

One charge, three requests. Now try reusing the key with a different amount:

```bash
curl -s -b cookies.txt -X POST localhost:3000/payments \
  -H "Content-Type: application/json" -H "Idempotency-Key: order-1001-pay" \
  -d '{"amount": 9999}'
# {"error":"This Idempotency-Key was already used with a different request"}
```

And here's what Redis is holding:

```
127.0.0.1:6379> SCAN 0 MATCH idem:*
1) "0"
2) 1) "idem:1:order-1001-pay"
127.0.0.1:6379> GET idem:1:order-1001-pay
"{\"status\":\"done\",\"fingerprint\":\"9d1c...\",\"statusCode\":201,\"body\":{\"chargeId\":\"ch_1\",\"amount\":499,\"status\":\"succeeded\"}}"
127.0.0.1:6379> TTL idem:1:order-1001-pay
(integer) 86312
```

### How should clients pick the key?

Generate **one key per user action**, not per HTTP attempt. When the user clicks Pay, the app creates a UUID (a random unique ID) and uses that same UUID for every retry of *that* click. A second, deliberate purchase gets a fresh key. In the browser that's just `crypto.randomUUID()`.

### Lock vs idempotency key

They look similar, so here's how I keep them apart:

| | Distributed lock | Idempotency key |
|---|---|---|
| Question it answers | "Is someone doing this **right now**?" | "Have we **already done** this exact request?" |
| Memory | Forgotten the moment the lock is released | Remembered for hours (with the result) |
| Who decides | The server | The client sends the key |
| Typical use | Cron jobs, report generation | Payments, orders, signups, emails |

You can use both together: a lock keeps two *different* workers apart, and an idempotency key keeps *repeats of the same request* apart.

### The honest limits

- **A crash at the worst moment.** Imagine the card gets charged, and the server dies *before* the response is saved. After 60 seconds the processing lease expires, the client retries, and the card is charged again. Redis alone can't close that gap. For real money, pass the same idempotency key to the payment provider too (Stripe and most others accept one), and enforce uniqueness in your database as well.
- **Our demo only wraps `res.json`.** Routes that answer with `res.send` or `res.sendStatus` bypass the saving step, so stick to `res.json` for idempotent routes, or extend the wrapper.
- **Saved errors stick.** A `400` is saved and replayed too, so a client that fixes its mistake must use a **new** key. Some APIs save only successes, and both choices are valid. Just document yours.
- **Memory.** 24 hours of saved responses adds up on a busy API. Keep response bodies small, or lower `RESULT_TTL_SECONDS`.

Duplicate requests are handled. Next, we need to deal with the opposite problem: users who send *too many* requests on purpose.

## Pattern 4: Sliding-window rate limiter

Remember the weak spot of our rate limiter from the last post? A fixed window resets on a schedule, so a clever client can send 5 requests at second 8 and 5 more at second 12. That's 10 requests in about 4 seconds, and the limiter is happy the whole time.

A **sliding window** fixes this by always asking one question: *"how many requests did this client make in the last 10 seconds?"* The window moves with the clock instead of snapping to fixed slots.

![Fixed vs sliding window](/images/redis/redis-patterns/sliding-window.svg)

### The idea

We keep one **sorted set** per client. Each request is a member, and its **score** is the time it arrived. Then for every new request:

1. Delete everything older than 10 seconds (`ZREMRANGEBYSCORE`).
2. Count what's left (`ZCARD`).
3. If the count is under the limit, add this request (`ZADD`). Otherwise, block it.

Those are several steps that must happen as one, otherwise two simultaneous requests could both squeeze in under the limit. That's a job for a Lua script, and we met one back in the locks section. A script runs **atomically** (nothing else can run in the middle of it).

### The code

Create `slidingLimiter.js`:

```js
import { randomUUID } from "node:crypto";
import { redis } from "./redis.js";

// Tip: start the server with RATE_LIMIT=100 while you experiment with other routes
const LIMIT = Number(process.env.RATE_LIMIT) || 5;
const WINDOW_MS = 10_000;

redis.defineCommand("slidingWindow", {
  numberOfKeys: 1,
  lua: `
    -- Use Redis's own clock, so several servers can't disagree about the time
    local t = redis.call("TIME")
    local now = t[1] * 1000 + math.floor(t[2] / 1000)
    local window, limit = tonumber(ARGV[1]), tonumber(ARGV[2])

    redis.call("ZREMRANGEBYSCORE", KEYS[1], 0, now - window)
    local count = redis.call("ZCARD", KEYS[1])

    if count >= limit then
      local oldest = redis.call("ZRANGE", KEYS[1], 0, 0, "WITHSCORES")
      return {0, count, tonumber(oldest[2]) + window - now}
    end

    redis.call("ZADD", KEYS[1], now, ARGV[3])
    redis.call("PEXPIRE", KEYS[1], window)
    return {1, count + 1, 0}
  `,
});

export async function slidingRateLimiter(req, res, next) {
  try {
    const [allowed, count, retryMs] = await redis.slidingWindow(
      `rate:sliding:${req.ip}`, WINDOW_MS, LIMIT, randomUUID()
    );

    res.set("X-RateLimit-Limit", LIMIT);
    res.set("X-RateLimit-Remaining", Math.max(0, LIMIT - count));

    if (!allowed) {
      res.set("Retry-After", Math.ceil(retryMs / 1000));
      return res.status(429).json({ error: "Too many requests. Take a breath." });
    }
    next();
  } catch (err) {
    console.error("Rate limiter error:", err.message);
    next(); // fail open, same choice as before
  }
}
```

A few notes:

- Every member needs to be **unique**, or two requests in the same millisecond would count as one. That's why we pass `randomUUID()`.
- When blocked, the script tells us how long until the *oldest* request leaves the window. That's the honest `Retry-After` value.
- The key is `rate:sliding:{ip}`, not `rate:{ip}`, so it can't collide with the string key from the fixed-window version if you still have it in Redis.

Plug it in **above your routes** in `server.js`, right after `cookieParser()`:

```js
import { slidingRateLimiter } from "./slidingLimiter.js";

app.use(slidingRateLimiter);
```

One heads-up: this limiter guards **every** route. If you get a `429` while testing the earlier patterns, wait 10 seconds, or restart the server with `RATE_LIMIT=100 node server.js`.

### Try it

```bash
for i in {1..7}; do curl -s -o /dev/null -w "request $i: %{http_code}\n" localhost:3000/health; done
```

```
request 1: 200
request 2: 200
request 3: 200
request 4: 200
request 5: 200
request 6: 429
request 7: 429
```

Peek inside Redis. Each request is one entry with its timestamp as the score:

```
127.0.0.1:6379> ZRANGE "rate:sliding:::1" 0 -1 WITHSCORES
```

Wait 10 seconds and the old entries slide out of the window, so you're allowed in again. And unlike before, no clever timing trick can sneak past the limit.

**The trade-off:** this version stores one entry per request, so it uses more memory than a single counter. For a limit of 5 or 100 per window, that's nothing. For a limit of a million, use the cheaper fixed-window counter and accept its quirks.

## Pattern 5: Pipelining and Lua scripts

Two quick tools to finish with. Both are about doing more with each trip to Redis.

Put the snippets below in a throwaway file called `scratch.js`. Start it with `import { redis } from "./redis.js";`, end it with `await redis.quit();` (so the script can exit), and run it with `node scratch.js`.

### Pipelining

Every command you send makes a **round trip** (your app asks, Redis answers, and both wait for the network in between). Redis itself answers in microseconds, but 1,000 commands sent one at a time means 1,000 trips. It's like going to the supermarket once per item.

**Pipelining** (sending many commands together and reading all the answers at once) fixes this:

```js
// Slow: 1,000 trips
for (let i = 0; i < 1000; i++) await redis.incr("bench");

// Fast: 1 trip
const pipeline = redis.pipeline();
for (let i = 0; i < 1000; i++) pipeline.incr("bench");
const results = await pipeline.exec(); // [[null, 1], [null, 2], ...]
```

Wrap each version in `console.time()` and `console.timeEnd()` and run them yourself. On a Docker Redis on your own laptop, the gap is already visible. On a Redis server in another data center, it's dramatic.

Two things to remember:

- A pipeline is only about **speed**. Other clients' commands can still slip between yours. If you need "all or nothing", use `multi()` like we did for sessions.
- Each result comes back as `[error, value]`, so check for errors per command instead of assuming everything worked.

### Lua scripts

We've already used two, one for unlocking and one for the sliding window. The rule of thumb is simple: **use a Lua script when you need to read something, decide, and then write, all without anyone interrupting.** Remember our hoodie? Here's a script that sells stock only if there's enough:

```js
redis.defineCommand("takeStock", {
  numberOfKeys: 1,
  lua: `
    local stock = tonumber(redis.call("GET", KEYS[1]) or "0")
    local want = tonumber(ARGV[1])
    if stock >= want then
      return redis.call("DECRBY", KEYS[1], want)
    end
    return -1
  `,
});

await redis.set("stock:hoodie", 3);
console.log(await redis.takeStock("stock:hoodie", 1)); // 2
console.log(await redis.takeStock("stock:hoodie", 1)); // 1
console.log(await redis.takeStock("stock:hoodie", 1)); // 0
console.log(await redis.takeStock("stock:hoodie", 1)); // -1 (sold out)
```

No matter how many customers click at once, stock never goes negative.

Keep scripts **short and fast**. Redis runs one thing at a time, so a slow script freezes everyone. Avoid loops over huge lists. Always pass key names through `KEYS` (not hard-coded inside the script), so Redis knows which keys you touch.

This is the complete project from [Redis Patterns for Real Apps](https://formal-syntax.pages.dev/posts/redis/redis-patterns-for-real-apps/), with every file in one place.

**Want to explore or run the code?** I've collected all the code from the post in this [GitHub repository](https://github.com/byte-curious/formal-syntax/blob/main/content/posts/redis/redis-patterns-code.md).

If you got lost somewhere along the way (it happens to the best of us), grab the code, run it, and then go back and read the explanations.
