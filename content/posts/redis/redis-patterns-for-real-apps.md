---
title: "Redis Patterns for Real Apps: Sessions, Locks, and APIs That Survive Retries"
date: 2026-12-23
draft: true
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

![Overview of the patterns we will build](/images/redis-patterns/patterns-overview.png)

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
