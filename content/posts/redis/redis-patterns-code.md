---
title: "Redis Patterns for Real Apps: Full Project Code"
date: 2026-12-26
draft: true
slug: "redis-patterns-code"
description: "The complete copy-paste Node.js project from the Redis Patterns for Real Apps post: sessions, locks, idempotency keys, a sliding-window rate limiter, and Lua scripts."
tags: ["redis", "nodejs", "express", "source-code"]
categories: ["Backend", "Redis"]
---

This is the complete project from [Redis Patterns for Real Apps](/posts/redis/redis-patterns-for-real-apps/), with every file in one place. If you got lost somewhere along the way (it happens to the best of us), copy this, run it, and then go back and read the explanations.

## Project structure

```
redis-patterns/
├── redis.js          # the Redis connection
├── sessions.js       # create, read, destroy sessions
├── auth.js           # requireAuth middleware
├── locks.js          # distributed lock + Lua unlock
├── idempotency.js    # idempotency-key middleware
├── slidingLimiter.js # sliding-window rate limiter
├── server.js         # the API that ties it all together
└── scratch.js        # pipelining and Lua stock demo
```

## Setup

You need **Docker** (runs software in isolated boxes called containers) and **Node.js 18 or newer**.

```bash
docker run -d --name redis-demo -p 6379:6379 redis:7

mkdir redis-patterns && cd redis-patterns
npm init -y
npm pkg set type=module
npm install express ioredis cookie-parser
```

This code is written for **Express 5**, which is what `npm install express` gives you today. Express 5 passes errors from `async` routes to the error handler automatically. On Express 4 it doesn't, so one failed Redis call could crash your server.

## redis.js

```js
import Redis from "ioredis";

// No arguments = connect to 127.0.0.1:6379, where our Docker container listens.
export const redis = new Redis();

redis.on("error", (err) => console.error("Redis error:", err.message));
```

## sessions.js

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
    .sadd(`user:${user.id}:sessions`, id) // remember this session for "log out everywhere"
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

export async function destroyAllSessions(userId) {
  const setKey = `user:${userId}:sessions`;
  const ids = await redis.smembers(setKey);

  const tx = redis.multi();
  ids.forEach((id) => tx.del(sessionKey(id)));
  tx.del(setKey);
  await tx.exec();
}
```

## auth.js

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

## locks.js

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

// Optional: wait your turn instead of giving up
export async function acquireLockWithRetry(resource, ttlMs, { retries = 10, delayMs = 200 } = {}) {
  for (let attempt = 0; attempt <= retries; attempt++) {
    const token = await acquireLock(resource, ttlMs);
    if (token) return token;

    // Wait a little, plus a random bit (jitter) so waiting servers don't retry in sync
    await new Promise((r) => setTimeout(r, delayMs + Math.random() * 100));
  }
  return null; // gave up
}
```

## idempotency.js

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

  // Scoped to the logged-in user (req.session comes from requireAuth)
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

## slidingLimiter.js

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
    next(); // fail open: if Redis is down, let requests through
  }
}
```

## server.js

```js
import express from "express";
import cookieParser from "cookie-parser";
import { redis } from "./redis.js";
import { createSession, destroySession, destroyAllSessions } from "./sessions.js";
import { requireAuth } from "./auth.js";
import { withLock } from "./locks.js";
import { idempotency } from "./idempotency.js";
import { slidingRateLimiter } from "./slidingLimiter.js";

const app = express();
app.use(express.json()); // lets us read JSON sent in request bodies
app.use(cookieParser()); // lets us read cookies
app.use(slidingRateLimiter); // the bouncer: runs before every route below

const sleep = (ms) => new Promise((resolve) => setTimeout(resolve, ms));

// A pretend user table. A real app uses a database and HASHED passwords.
const users = {
  "ada@example.com": { id: "1", name: "Ada", role: "admin", password: "secret123" },
  "linus@example.com": { id: "2", name: "Linus", role: "member", password: "hunter2" },
};

app.get("/health", async (req, res) => {
  const pong = await redis.ping();
  res.json({ status: "ok", redis: pong });
});

// ---------- Pattern 1: sessions ----------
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

// Bonus: kill every session this user has
app.post("/logout-all", requireAuth, async (req, res) => {
  await destroyAllSessions(req.session.userId);
  res.clearCookie("sid");
  res.json({ message: "Logged out everywhere" });
});

// ---------- Pattern 2: distributed lock ----------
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

// ---------- Pattern 3: idempotency keys ----------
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

// Catch-all for anything unexpected (Express 5 sends async errors here)
app.use((err, req, res, next) => {
  console.error(err);
  res.status(500).json({ error: "Something went wrong" });
});

app.listen(process.env.PORT || 3000, () =>
  console.log(`API running on http://localhost:${process.env.PORT || 3000}`)
);
```

## scratch.js

A throwaway file for Pattern 5. Run it with `node scratch.js`.

```js
import { redis } from "./redis.js";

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

// 1) Pipelining: 1,000 trips vs 1 trip
console.time("one by one");
for (let i = 0; i < 1000; i++) await redis.incr("bench");
console.timeEnd("one by one");

console.time("pipeline");
const pipeline = redis.pipeline();
for (let i = 0; i < 1000; i++) pipeline.incr("bench");
await pipeline.exec();
console.timeEnd("pipeline");

await redis.del("bench");

// 2) Lua: sell stock only if there's enough
await redis.set("stock:hoodie", 3);
for (let i = 0; i < 4; i++) {
  console.log(await redis.takeStock("stock:hoodie", 1)); // 2, 1, 0, -1
}

await redis.quit(); // close the connection so the script can exit
```

## Run and test it

The rate limiter allows only 5 requests per 10 seconds, and that applies to **every** route. Start with a higher limit while you explore:

```bash
RATE_LIMIT=100 node server.js
```

Then, in another terminal:

```bash
# Pattern 1: log in, then call a protected route
curl -s -c cookies.txt -X POST localhost:3000/login \
  -H "Content-Type: application/json" \
  -d '{"email":"ada@example.com","password":"secret123"}'
curl -s -b cookies.txt localhost:3000/profile

# Pattern 2: two reports at once. One wins, one gets a 409
curl -s -b cookies.txt -X POST localhost:3000/reports/42/generate &
curl -s -b cookies.txt -X POST localhost:3000/reports/42/generate &
wait

# Pattern 3: the same payment twice. One real charge
for i in 1 2; do
  curl -s -b cookies.txt -X POST localhost:3000/payments \
    -H "Content-Type: application/json" -H "Idempotency-Key: order-1001-pay" \
    -d '{"amount": 499}'; echo
done
```

To see the sliding window in action, restart with the default limit (`node server.js`) and run:

```bash
for i in {1..7}; do curl -s -o /dev/null -w "request $i: %{http_code}\n" localhost:3000/health; done
```

Requests 1 to 5 should return `200`, and 6 and 7 should return `429`. If a key ever looks odd, peek inside Redis with `docker exec -it redis-demo redis-cli`, and use `SCAN`, not `KEYS`, because we learned our lesson.
