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

![Overview of the patterns we will build](/images/redis/patterns-overview.svg)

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

![How a session works](/images/redis-patterns/session-flow.svg)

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
  const { email, password } = req.body;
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
