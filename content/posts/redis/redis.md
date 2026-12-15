---
title: "Your First Step into Redis: A Complete Developer's Guide"
date: 2026-11-25
featured: true
author: "Anurag Mishra"
tags:  ['redis', 'caching', 'rate-limiting', 'backend']

---
Hello everyone!

This is my first post of this winter, and I thought I'd start with something I've been exploring recently: **Redis.**

I'm planning to write a series of blogs to help beginners get comfortable with Redis, BullMQ, Pub/Sub, and related concepts.

But I don't want this series to be just about reading theory or memorising definitions. I want us to understand how things work, implement what we learn, and gradually build something practical along the way.

Even though I've already worked with Redis and BullMQ in my projects, there's always more to explore than what we come across while implementing something. Sometimes, you know how to use a particular feature, but there's still more to understand about how it actually works behind the scenes. While writing these blogs, I'll also be revisiting some concepts, exploring their internals, and sharing the interesting things I discover along the way.

The idea is simple: share what I've learned so far, explore what I haven't, and hopefully make the journey useful for others too.

Let's start with Redis! 🚀

## What is Redis?

Redis stands for **Re**mote **Di**ctionary **S**erver. And no, it won't help you win at Scrabble.

It's an open-source (the code is public, free to use, and anyone can contribute), **in-memory data store**. Two ideas are packed into that phrase:

- **Data store:** a place where you can save, read, and delete data, just like a database.
- **In-memory:** the data lives in RAM (the fast, temporary working memory of your computer) instead of on disk (the slower, permanent storage where your files live).

The easiest way to picture it is a giant dictionary. You save a **value** (the data itself) under a **key** (its unique name), and you get it back by asking for that key.

```
"user:1:name"  →  "Ada"
"page:views"   →  "10482"
```

Salvatore Sanfilippo built it in 2009 because his own project was choking on slow database reads. He fixed his problem, and accidentally fixed a few million other people's too.

## Why is memory so much faster than disk?

Because RAM doesn't have to go looking for your data. It just hands it over.

| Storage | Typical access time |
|---|---|
| RAM | ~100 nanoseconds (billionths of a second) |
| SSD (the flash storage in modern laptops) | ~100 microseconds (millionths of a second) |
| Spinning hard disk | ~10 milliseconds (thousandths of a second) |

RAM is roughly **1,000x faster than an SSD**. On top of that, Redis skips fancy query planning (the database's step of working out the best way to answer a question) and works with simple data structures (organized formats for holding data, like lists or sets) right in memory. So most commands finish in well under a millisecond.

Redis also runs commands on a **single main thread** (one worker doing one job at a time). Sounds like a weakness, right? It's actually a feature. There are no locks (the "wait your turn" rules programs use when sharing data) to fight over, and every command is **atomic** (it runs completely or not at all, and nothing can sneak in halfway through). Remember this, because it saves us a lot of pain when we build the rate limiter.

## More than a key-value store

Most simple key-value stores only know about strings (plain text or numbers). Redis values can be real data structures: **strings, hashes, lists, sets, and sorted sets**. Don't worry about what those mean yet, we'll go through each one in Section 3.

The cool part is that Redis operates on them directly. "Add this player to a ranking" or "push this job onto a queue" is a single command. Your app doesn't need to fetch the data, tweak it, and save it back like it's doing homework.

## Why does Redis exist?

Databases like PostgreSQL or MySQL (popular databases that organize data into tables, like spreadsheets) store data on disk. That's safe and durable (it survives crashes and restarts), but every query (a request for data) costs time. When thousands of users ask for the same data again and again, your database becomes the **bottleneck** (the slowest part that holds everything else back) and starts sweating.

Think of a **library and your desk**. The database is the library: it has everything, but fetching a book means a walk. Redis is your desk: it only holds what you're using right now, so you grab it instantly. (Yes, my desk is messy too, but I always know where things are.)

So Redis usually doesn't replace your database. It sits **in front of it** as a fast layer.

| | Traditional database | Redis |
|---|---|---|
| Stores data in | Disk | RAM |
| Speed | Milliseconds | Sub-millisecond |
| Strength | Large, durable, queryable data | Speed and simple structures |
| Cost per GB | Low | High (your wallet will notice) |

## The cache-aside pattern

The most common use of Redis is **caching** (keeping a quick-access copy of data so you don't have to fetch it from the slow source every time). The most common way to do it is called cache-aside:

1. A request arrives.
2. The app checks Redis first.
3. **Hit** (the data is in the cache): return it immediately.
4. **Miss** (the data is not in the cache): query the database, store the result in Redis with an expiry time (a timer after which Redis deletes it automatically), then return it.

![Cache-aside pattern](/images/redis/cache-aside.svg)

Only the first request pays the price of the slow query. Everyone after that gets the answer from memory, until the cached copy expires.

## What is Redis used for?

- **Caching:** speeding up slow queries and API responses (the data your server sends back to apps)
- **Sessions:** remembering who is logged in, so users don't have to sign in on every click
- **Rate limiting:** politely telling aggressive clients to calm down (limiting how many requests one user can make)
- **Leaderboards:** real-time rankings, like a game's top players list
- **Queues:** lines of background jobs waiting to be processed, like sending emails
- **Pub/Sub** (publish/subscribe): real-time messaging where one service broadcasts and others listen

We'll build three of these in this post.

## The catch

Redis isn't free magic. RAM costs far more than disk, so you can't stuff everything into it. And by default, data in memory can vanish if the server crashes. Redis has **persistence** options (ways to save memory data to disk) for that, which we'll cover in Section 6.

There's also the old programmer joke: *"There are only two hard things in computer science: cache invalidation (knowing when a cached copy has gone stale and must be thrown out) and naming things."* Once you start caching, you'll understand why it's funny and why it hurts.

That's why I think of Redis as a **fast sidekick** to your main database, never a replacement.

## Setting up Redis

Enough theory. Let's get a real Redis running on your machine.

The easiest way is **Docker** (a tool that runs software inside isolated boxes called containers, so you don't have to install anything messy on your computer). If you don't have it yet, grab Docker Desktop from the official site. If you'd rather not use Docker at all, Redis also has a free cloud version, but we'll stick with Docker here.

Run this in your terminal:

```bash
docker run -d --name redis-demo -p 6379:6379 redis:7
```

That's one line, but it does a lot:

- `docker run`: start a new container (one running box).
- `-d`: run it in the background (detached mode), so it doesn't hog your terminal.
- `--name redis-demo`: give the container a name, so we don't have to deal with a random ID.
- `-p 6379:6379`: connect port 6379 on your computer to port 6379 inside the container. A **port** is like a numbered door that programs use to talk to each other, and 6379 is Redis's default door.
- `redis:7`: the image (a ready-made package of the software) to use, in this case Redis version 7.

The first run downloads the image, so give it a moment. Then check that it's alive:

```bash
docker ps
```

You should see `redis-demo` in the list.

## Meet redis-cli

Redis comes with `redis-cli`, a **CLI** (command line interface, meaning you type commands instead of clicking buttons) for talking to the server. Open it inside the container:

```bash
docker exec -it redis-demo redis-cli
```

You'll land on a prompt like this:

```
127.0.0.1:6379>
```

(`127.0.0.1` just means "this computer". Redis is running at home.)

Let's say hello:

```
127.0.0.1:6379> PING
PONG
```

If you see `PONG`, congratulations, you have a working Redis server. Yes, that's the whole handshake. Very dramatic, I know.

Now your first real commands:

```
127.0.0.1:6379> SET greeting "hello redis"
OK
127.0.0.1:6379> GET greeting
"hello redis"
127.0.0.1:6379> DEL greeting
(integer) 1
127.0.0.1:6379> GET greeting
(nil)
```

- `SET` saves a value under a key.
- `GET` reads it back.
- `DEL` deletes it and tells you how many keys it removed.
- `(nil)` is Redis saying "nothing here". Not an error, just an empty answer.

Type `exit` to leave the CLI. 

## Handy Docker commands

When you're done for the day:

```bash
docker stop redis-demo     # pause it
docker start redis-demo    # bring it back
docker rm -f redis-demo    # delete it completely
```

If Docker complains that port 6379 is already in use, you probably have another Redis running. Stop it, or change the left number, like `-p 6380:6379`.

Setup done. From here on, everything we do is just commands and code.

## Redis data types

Here's where Redis stops being "just a dictionary" and starts being fun. Every value in Redis has a **type** (the kind of data it holds and the commands that work on it). There are five you need to know, and honestly they cover most of what you'll ever use.

![Redis data types](/images/redis/data-types.svg)

Open `redis-cli` again and follow along. Typing the commands yourself beats reading them, I promise.

### 1. Strings

The simplest type. A string holds text, a number, or even a small chunk of JSON (a common text format for sending data around). You already used `SET` and `GET`, so let's meet a more interesting command:

```
127.0.0.1:6379> SET page:views 0
OK
127.0.0.1:6379> INCR page:views
(integer) 1
127.0.0.1:6379> INCR page:views
(integer) 2
```

`INCR` (short for increment) adds 1 to a number stored in a key. Remember how I said every command is atomic (it can't be interrupted halfway)? This is where it pays off. If 1,000 users hit your site at the same moment, Redis will count all 1,000, with no lost clicks and no arguments.

**Use it for:** counters, cached values, and anything that's just "one key, one value".

### 2. Hashes

A hash is like a tiny object (a bundle of named fields) stored under one key. Think of a row in a spreadsheet.

```
127.0.0.1:6379> HSET user:1 name "Ada" age 25 city "London"
(integer) 3
127.0.0.1:6379> HGET user:1 name
"Ada"
127.0.0.1:6379> HINCRBY user:1 age 1
(integer) 26
127.0.0.1:6379> HGETALL user:1
1) "name"
2) "Ada"
3) "age"
4) "26"
5) "city"
6) "London"
```

- `HSET` sets one or more fields.
- `HGET` reads one field.
- `HINCRBY` changes a number inside one field.
- `HGETALL` returns everything (field, value, field, value...).

You could store the same user as a JSON string, but then changing one field means reading, editing, and re-saving the whole thing. With a hash, you touch only the field you care about.

**Use it for:** user profiles, settings, any "object with fields".

### 3. Lists

A list is an ordered collection of items, in the order you added them. Items can repeat.

```
127.0.0.1:6379> RPUSH tasks "write blog" "drink coffee" "deploy"
(integer) 3
127.0.0.1:6379> LRANGE tasks 0 -1
1) "write blog"
2) "drink coffee"
3) "deploy"
127.0.0.1:6379> LPOP tasks
"write blog"
127.0.0.1:6379> LLEN tasks
(integer) 2
```

- `RPUSH` adds items to the right end (the back). `LPUSH` adds to the left end (the front).
- `LRANGE tasks 0 -1` reads a slice of the list. `0` means the first item and `-1` means the last one, so this reads everything.
- `LPOP` removes and returns the item at the front.
- `LLEN` returns the length.

Push at the back, pop from the front, and you get a **queue** (a line where the first one in is the first one out, like at a chai stall). That's exactly how many background job systems work.

**Use it for:** queues, recent activity feeds, "last 10 things that happened".

### 4. Sets

A set is a collection of **unique** items, in no particular order. Add the same thing twice and Redis quietly ignores the second one.

```
127.0.0.1:6379> SADD tags "redis" "cache" "redis"
(integer) 2
127.0.0.1:6379> SMEMBERS tags
1) "cache"
2) "redis"
127.0.0.1:6379> SISMEMBER tags "redis"
(integer) 1
127.0.0.1:6379> SISMEMBER tags "sql"
(integer) 0
```

I added three items, but Redis reported `2`, because the duplicate `"redis"` was ignored. `SISMEMBER` asks "is this in the set?" and answers `1` (yes) or `0` (no). Your order from `SMEMBERS` may look different from mine, and that's normal, since sets have no order.

**Use it for:** tags, unique visitors, "who liked this post", and anywhere duplicates would be a bug.

### 5. Sorted sets

This is my favorite, and the star of our leaderboard later. A sorted set is like a set (unique items), but every item has a **score** (a number attached to it). Redis keeps the items sorted by score at all times, automatically.

```
127.0.0.1:6379> ZADD leaderboard 100 "ada" 250 "linus" 180 "grace"
(integer) 3
127.0.0.1:6379> ZREVRANGE leaderboard 0 -1 WITHSCORES
1) "linus"
2) "250"
3) "grace"
4) "180"
5) "ada"
6) "100"
127.0.0.1:6379> ZINCRBY leaderboard 100 "ada"
"200"
127.0.0.1:6379> ZREVRANK leaderboard "ada"
(integer) 1
```

- `ZADD` adds items with their scores.
- `ZREVRANGE` lists items from the **highest** score to the lowest (the `REV` means reversed). `WITHSCORES` shows the numbers too.
- `ZINCRBY` bumps a score. Ada just earned 100 points.
- `ZREVRANK` returns an item's position in the ranking, counting from 0. Ada is now `1`, which means second place.

Notice what you didn't do: you never wrote a sorting step. Redis does the sorting while inserting, so reading the top 10 stays fast even with millions of players. It's the only thing in tech that stays sorted without being asked, unlike my downloads folder.

**Use it for:** leaderboards, rankings, "top 10" lists, and anything scheduled by time or priority.

### A quick word on naming keys

You've seen names like `user:1` and `page:views`. That's a convention (an agreed habit, not a rule): use colons to group related keys, such as `user:1:name` or `cache:product:42`. This is called **namespacing** (adding a prefix so names from different features never collide). Keys are also case-sensitive, so `User:1` and `user:1` are two different keys, and yes, that will bite you at least once.

### Which one should I pick?

- One value or a counter? **String.**
- An object with several fields? **Hash.**
- Order matters, or you need a queue? **List.**
- Uniqueness matters? **Set.**
- Ranking by a number? **Sorted set.**

Redis has a few more types (streams, bitmaps, and others), but these five will carry you a long way. Next up: giving your data an expiry date.

## Giving your data an expiry date

So far everything we saved stays forever (or at least until Redis restarts). That's not always what we want. Think about a login OTP (one-time password) that should die after 30 seconds, or a cached API response that goes stale after a minute.

Redis handles this with **TTL**, short for **time to live** (how many seconds a key has left before Redis deletes it automatically). Think of it as the "this message will self-destruct" feature from spy movies, minus the dramatic smoke.

The easiest way is to set it while saving:

```
127.0.0.1:6379> SET otp:ada "482913" EX 30
OK
127.0.0.1:6379> TTL otp:ada
(integer) 28
```

`EX 30` means "expire in 30 seconds", and `TTL` shows how many seconds are left. Wait half a minute and try again:

```
127.0.0.1:6379> GET otp:ada
(nil)
127.0.0.1:6379> TTL otp:ada
(integer) -2
```

The key is gone, as if it never existed. No cleanup code, no scheduled job, nothing for you to write.

### Reading the TTL numbers

`TTL` has two special answers, and they confuse everyone at first:

| Answer | Meaning |
|---|---|
| A positive number | Seconds left before the key disappears |
| `-1` | The key exists but has **no expiry** (it will live forever) |
| `-2` | The key **doesn't exist** (never created, or already expired) |

### Adding or removing an expiry later

You don't have to decide at creation time. You can attach, change, or remove a TTL on an existing key:

```
127.0.0.1:6379> SET session:ada "abc123"
OK
127.0.0.1:6379> TTL session:ada
(integer) -1
127.0.0.1:6379> EXPIRE session:ada 60
(integer) 1
127.0.0.1:6379> PERSIST session:ada
(integer) 1
127.0.0.1:6379> TTL session:ada
(integer) -1
```

- `EXPIRE key seconds` attaches a timer to a key that already exists.
- `PERSIST key` removes the timer, so the key lives on.
- Need more precision? `PEXPIRE` and `PTTL` work the same way but in **milliseconds** (thousandths of a second).

You'll also see an older command, `SETEX key seconds value`, which does "save + set expiry" in one step. It's the same as `SET key value EX seconds`. Both are fine, and our project code will use the `SET ... EX` style.

### The gotcha that gets everyone

Here's the one that bites people in real projects. Watch this:

```
127.0.0.1:6379> SET promo "SAVE20" EX 100
OK
127.0.0.1:6379> SET promo "SAVE30"
OK
127.0.0.1:6379> TTL promo
(integer) -1
```

Overwriting a key with a plain `SET` **wipes its expiry**. The key quietly turned immortal, and nothing warned you. If you update a value that should still expire, pass `EX` again (or use `SET promo "SAVE30" KEEPTTL` to keep the old timer).

I once spent an embarrassing amount of time wondering why my "temporary" keys were still alive a week later. Learn from my pain.

### How does Redis actually delete expired keys?

Redis doesn't stare at a thousand clocks all day. It uses two tricks:

1. **Lazy deletion:** when you ask for a key, Redis first checks if it has expired. If yes, it deletes it and answers `(nil)`.
2. **Periodic sampling:** several times per second, Redis picks a random batch of keys that have a TTL and deletes the expired ones.

So an expired key might sit in memory for a short while before it's physically removed, but you'll never be able to *read* it. For us, that's all we need to know.

### Why this makes Redis a natural cache

Remember the cache-aside pattern from the start? Every cached copy needs an expiry, otherwise it goes stale (outdated compared to the real data) and you serve old answers forever. TTL is the answer to "when do I throw this away?", and it's the simplest defence against that cache invalidation joke from earlier. It doesn't solve it completely, but it stops the bleeding.

A good rule of thumb: the faster your data changes, the shorter the TTL. A stock price might get 5 seconds. A blog post might get an hour.

Now we have all the building blocks. Time to build something real.


## Let's build something

Time to stop poking at `redis-cli` and write real code. We'll build one small **API** (a program that other apps talk to over the internet) using **Node.js** (JavaScript that runs outside the browser) and **Express** (a popular, minimal web framework for Node). It will have three features, all powered by Redis:

1. **Response caching:** make a slow endpoint (a URL your API responds to) fast.
2. **Rate limiting:** stop one client from spamming us.
3. **Leaderboard:** a live top-players ranking.

Here's the big picture before we write anything:

![Mini project architecture](/images/redis/project-architecture.svg)

Every request passes through the rate limiter first, then reaches the feature it wants, and each feature keeps its data in its own Redis key.

### Setup

Make sure your Redis container from Section 2 is running (`docker start redis-demo` if not) and you have Node.js 18 or newer. Then:

```bash
mkdir redis-demo-api && cd redis-demo-api
npm init -y
npm pkg set type=module
npm install express ioredis
```

- `npm` (Node's package manager, the thing that downloads libraries for you) installs two packages.
- `ioredis` is a **client library** (code that lets your app talk to a server, here Redis).
- `type=module` lets us use modern `import` syntax instead of the older `require`.

Our project will have three small files:

```
redis-demo-api/
├── redis.js     # the Redis connection
├── db.js        # a fake, slow database
└── server.js    # the API itself
```

### Connecting to Redis

`redis.js`:

```js
import Redis from "ioredis";

// With no arguments, ioredis connects to 127.0.0.1:6379,
// exactly where our Docker container is listening.
export const redis = new Redis();

redis.on("error", (err) => console.error("Redis error:", err.message));
```

That's the whole connection. We create it once and share it everywhere. (Don't create a new connection per request, your Redis server will not appreciate the surprise party.)

### A fake slow database

We don't want to install a real database just for a demo, so we'll fake one that is deliberately slow. This is our "library" from the desk analogy.

`db.js`:

```js
const products = {
  1: { id: 1, name: "Mechanical Keyboard", price: 79 },
  2: { id: 2, name: "Noise-Cancelling Headphones", price: 199 },
  3: { id: 3, name: "Standing Desk", price: 349 },
};

const sleep = (ms) => new Promise((resolve) => setTimeout(resolve, ms));

export async function getProductFromDb(id) {
  await sleep(500); // pretend the database is having a Monday
  return products[id] ?? null;
}

export async function updateProductPrice(id, price) {
  await sleep(500);
  const product = products[id];
  if (!product) return null;
  product.price = price;
  return product;
}
```

Every read takes half a second. Real databases are usually faster than that, but this makes the difference easy to see.

## Feature 1: Response caching

We'll use the **cache-aside** pattern from Section 1, which I promise I haven't forgotten.

`server.js`:

```js
import express from "express";
import { redis } from "./redis.js";
import { getProductFromDb, updateProductPrice } from "./db.js";

const app = express();
app.use(express.json()); // lets us read JSON sent in request bodies

const CACHE_TTL_SECONDS = 60;

app.get("/products/:id", async (req, res) => {
  const { id } = req.params;
  const key = `cache:product:${id}`;

  // 1. Check Redis first
  const cached = await redis.get(key);
  if (cached) {
    return res.json({ source: "cache", data: JSON.parse(cached) });
  }

  // 2. Cache miss: ask the (slow) database
  const product = await getProductFromDb(id);
  if (!product) {
    return res.status(404).json({ error: "Product not found" });
  }

  // 3. Save it in Redis with an expiry, then respond
  await redis.set(key, JSON.stringify(product), "EX", CACHE_TTL_SECONDS);
  res.json({ source: "database", data: product });
});

app.listen(3000, () => console.log("API running on http://localhost:3000"));
```

Walking through it:

- `cache:product:${id}` is our namespaced key (remember the naming tip from Section 3), for example `cache:product:1`.
- Redis only stores strings, so we use `JSON.stringify` (turn an object into text) when saving and `JSON.parse` (turn text back into an object) when reading. This is called **serialization**.
- `"EX", 60` is the same expiry flag you used in `redis-cli`, now written in code.
- I added a `source` field to the response, purely so we can *see* where the data came from.

### Try it

Start the server:

```bash
node server.js
```

In another terminal, call the endpoint twice. `curl` (a command line tool for sending web requests) will also print how long each call took:

```bash
curl -s -w "\nTime: %{time_total}s\n" localhost:3000/products/1
curl -s -w "\nTime: %{time_total}s\n" localhost:3000/products/1
```

You should see something like this:

```
{"source":"database","data":{"id":1,"name":"Mechanical Keyboard","price":79}}
Time: 0.512s

{"source":"cache","data":{"id":1,"name":"Mechanical Keyboard","price":79}}
Time: 0.004s
```

The first call took about half a second. The second took a few milliseconds. Same data, roughly **100x faster**, and all we added was a few lines. That's the moment I fell in love with Redis.

Peek inside Redis to see what we created:

```
127.0.0.1:6379> GET cache:product:1
"{\"id\":1,\"name\":\"Mechanical Keyboard\",\"price\":79}"
127.0.0.1:6379> TTL cache:product:1
(integer) 41
```

Our JSON is sitting there with a countdown ticking. In 60 seconds it vanishes, and the next request refills it.

### The stale data problem

Now the part I warned you about with that cache invalidation joke. What happens when the price changes? For up to 60 seconds, users would still see the old price. That's called **stale data** (outdated data that no longer matches the source).

The fix is simple: when we update the database, we **delete** the cached copy, so the next read fetches fresh data. Add this route to `server.js`, above `app.listen`:

```js
app.put("/products/:id", async (req, res) => {
  const { id } = req.params;
  const price = Number(req.body.price);

  const product = await updateProductPrice(id, price);
  if (!product) {
    return res.status(404).json({ error: "Product not found" });
  }

  await redis.del(`cache:product:${id}`); // throw away the stale copy
  res.json({ updated: product });
});
```

Test it (restart the server first so it picks up the change):

```bash
curl -s localhost:3000/products/1                 # fills the cache
curl -s -X PUT localhost:3000/products/1 \
  -H "Content-Type: application/json" \
  -d '{"price": 59}'                              # updates DB + deletes cache
curl -s localhost:3000/products/1                 # fresh price, source: database
```

Between the TTL and the explicit delete, we've got a solid and simple caching setup. Is it perfect? No. Cache invalidation never is. But it's the version most real apps start with.

## Feature 2: Rate limiter

Picture a nightclub with a bouncer who has one rule: five entries per person every ten seconds. Try a sixth and you get a polite but firm "not tonight". That's a **rate limiter** (a guard that caps how many requests one client can make in a given time).

Why bother? A buggy script stuck in a loop, someone guessing passwords, or a bot scraping your site can all hammer your API until it falls over. A rate limiter stops them at the door.

Here's the plan, called a **fixed window** (a time slot, like 10 seconds, with a request counter that resets when the slot ends):

![Rate limiter flow](/images/redis/rate-limiter-flow.svg)

1. Each client (identified by IP address) gets a counter key like `rate:{ip}`.
2. Every request adds 1 to that counter.
3. The first request of a window also starts a 10-second timer on the key.
4. If the counter goes over 5, we reply with `429` (the standard HTTP status code for "Too Many Requests").
5. When the timer runs out, Redis deletes the key and the client starts fresh.

You already know both ingredients from earlier: `INCR` from Section 3 and expiry from Section 4.

### Why not just GET, add 1, and SET?

You could write it the "obvious" way:

```js
// ❌ Don't do this
const count = Number(await redis.get(key)) || 0;
await redis.set(key, count + 1);
```

It looks fine, until two requests arrive at the same moment. Both read `3`, both write `4`, and one request vanishes from the count. That's a **race condition** (a bug where the result depends on which of two simultaneous operations wins). A clever attacker could sneak well past your limit.

`INCR` fixes this. It reads, adds, and saves in **one atomic step**, so Redis counts every request. This is the payoff of that single-thread story from Section 1.

### The middleware

We'll write this as **middleware** (a function that sits between the request and your route, and can approve or reject the request before the route ever runs).

Create `ratelimit.js`:

```js
import { redis } from "./redis.js";

const LIMIT = 5;            // max requests...
const WINDOW_SECONDS = 10;  // ...per this many seconds

export async function rateLimiter(req, res, next) {
  const key = `rate:${req.ip}`;

  try {
    // MULTI groups commands into one transaction (a bundle that runs
    // together, with nothing else squeezed in between them)
    const results = await redis
      .multi()
      .incr(key)                         // count this request
      .expire(key, WINDOW_SECONDS, "NX") // start the timer only if none exists
      .ttl(key)                          // how many seconds are left?
      .exec();

    const count = results[0][1]; // each result is [error, value]
    const ttl = results[2][1];

    res.set({
      "X-RateLimit-Limit": LIMIT,
      "X-RateLimit-Remaining": Math.max(0, LIMIT - count),
    });

    if (count > LIMIT) {
      res.set("Retry-After", ttl);
      return res.status(429).json({
        error: "Too many requests. Take a breath.",
        retryAfterSeconds: ttl,
      });
    }

    next(); // under the limit, let the request through
  } catch (err) {
    // If Redis is down, let requests through instead of blocking everyone.
    // This is called "failing open".
    console.error("Rate limiter error:", err.message);
    next();
  }
}
```

A few things worth explaining:

- **`NX`** means "only if it doesn't exist". So `EXPIRE ... NX` starts the timer on the first request, and later requests don't keep resetting it. Without `NX`, a steady client would extend its own window forever.
- Why `INCR` and `EXPIRE` in a `MULTI` instead of two separate calls? If the server crashed between them, the key would exist without a timer, and that client would be blocked **forever**. Bundled together, both run or neither does.
- **Headers** (extra labels attached to a response) like `X-RateLimit-Remaining` and `Retry-After` tell well-behaved clients how many tries they have left and when to come back.
- **Failing open** is a design choice: if Redis dies, we'd rather let traffic through than take the whole API down. For a login endpoint you might choose the opposite and fail closed.

`NX` for `EXPIRE` needs Redis 7.0 or newer, which is what our Docker image already runs.

### Plug it in

In `server.js`, import it and register it **before** your routes, so every request passes the bouncer first:

```js
import { rateLimiter } from "./ratelimit.js";

app.use(express.json());
app.use(rateLimiter); // 👈 new: runs before every route below
```

### Try it

Restart the server and fire 7 requests in a row (this loop works in bash and zsh):

```bash
for i in {1..7}; do curl -s -o /dev/null -w "request $i: %{http_code}\n" localhost:3000/products/1; done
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

Five pass, then the bouncer steps in. See the full response of a blocked request:

```bash
curl -i localhost:3000/products/1
```

You'll see `HTTP/1.1 429 Too Many Requests`, a `Retry-After` header, and our JSON message. Wait 10 seconds, try again, and you're back in.

Peek inside Redis while you're blocked:

```
127.0.0.1:6379> KEYS rate:*
1) "rate:::1"
127.0.0.1:6379> GET "rate:::1"
"8"
127.0.0.1:6379> TTL "rate:::1"
(integer) 6
```

Your key may look like `rate:::1` or `rate:::ffff:127.0.0.1`, depending on your machine. Those colons are just an **IPv6** address (the newer style of IP address). One small warning: `KEYS` scans everything, which is fine for a tiny demo but a bad idea on a big production server.

### Where this simple version falls short

I'd be lying if I called it perfect:

- **Burst at the edges:** a client can send 5 requests at the very end of one window and 5 more at the start of the next, so 10 requests in a couple of seconds. Fixing that needs a **sliding window** (a window that moves with time instead of snapping to fixed slots), which you can build with the sorted sets from Section 3.
- **Behind a proxy:** if your app sits behind something like Nginx or a cloud load balancer (a server that spreads traffic across machines), `req.ip` will be the proxy's address, so everyone shares one counter. In Express you fix that with `app.set("trust proxy", 1)`.

For a first rate limiter, though, ten lines of Redis got us surprisingly far.

## Feature 3: Leaderboard

Every game, quiz app, and coding contest has one: a live ranking of the top players. It sounds easy until you try it with a normal database. Every time a score changes, you'd need to re-sort potentially millions of rows (records) just to answer "who's in the top 10?". Slow, and a little painful.

This is exactly what the **sorted set** from Section 3 was built for. Redis keeps the players ordered by score the whole time, so asking for the top 10 is cheap. Under the hood, adding or updating a player costs **O(log N)** (a way of saying it barely slows down as the data grows, so 1 million players is only a bit slower than 1,000).

We'll build three endpoints:

| Endpoint | What it does | Redis command |
|---|---|---|
| `POST /scores` | Add points to a player | `ZINCRBY` |
| `GET /leaderboard` | Show the top players | `ZREVRANGE ... WITHSCORES` |
| `GET /leaderboard/:player` | Show one player's rank and score | `ZREVRANK` + `ZSCORE` |

All of them use a single key called `leaderboard`.

### Adding points

Add this to `server.js`, above `app.listen`:

```js
const LEADERBOARD_KEY = "leaderboard";

app.post("/scores", async (req, res) => {
  const { player, points } = req.body;

  // Basic input check (a real app would validate more)
  if (typeof player !== "string" || !player.trim() || !Number.isFinite(points)) {
    return res
      .status(400)
      .json({ error: "Send a player (string) and points (number)" });
  }

  // ZINCRBY adds points, and creates the player if they don't exist yet
  const newScore = await redis.zincrby(LEADERBOARD_KEY, points, player.trim());
  res.json({ player: player.trim(), score: Number(newScore) });
});
```

`ZINCRBY` is doing a lot of quiet work here. If the player is new, Redis creates them with that score. If they already exist, Redis adds the points. And since it's atomic, two players scoring at the same instant can't overwrite each other. No "read the old score, add, save" dance, which, as we learned in the rate limiter, is a race condition waiting to happen.

### Showing the top players

```js
app.get("/leaderboard", async (req, res) => {
  // Default to the top 10, and never allow more than 100
  const limit = Math.min(Number(req.query.limit) || 10, 100);

  // Returns a flat array: [player1, score1, player2, score2, ...]
  const raw = await redis.zrevrange(LEADERBOARD_KEY, 0, limit - 1, "WITHSCORES");

  const leaderboard = [];
  for (let i = 0; i < raw.length; i += 2) {
    leaderboard.push({
      rank: i / 2 + 1,
      player: raw[i],
      score: Number(raw[i + 1]),
    });
  }

  res.json(leaderboard);
});
```

Redis hands the result back as one flat list, alternating player and score (the same shape you saw in `redis-cli`). The loop just walks through it two items at a time and turns each pair into a nice object. `0` to `limit - 1` is the range of positions we want, so `0` to `9` gives the top 10.

### Finding one player's rank

```js
app.get("/leaderboard/:player", async (req, res) => {
  const { player } = req.params;

  const [rank, score] = await Promise.all([
    redis.zrevrank(LEADERBOARD_KEY, player),
    redis.zscore(LEADERBOARD_KEY, player),
  ]);

  if (rank === null) {
    return res.status(404).json({ error: "Player not found" });
  }

  // Redis ranks start at 0, humans start at 1
  res.json({ player, rank: rank + 1, score: Number(score) });
});
```

- `ZREVRANK` returns the position counting from the highest score. Position `0` means first place, so we add 1 for humans.
- `ZSCORE` returns the player's score.
- `Promise.all` (a JavaScript tool that runs several async tasks at the same time and waits for all of them) fires both Redis calls together instead of one after the other.
- If the player doesn't exist, both commands return `null`, and we answer with a 404.

### Try it

Restart the server and add some players:

```bash
curl -s -X POST localhost:3000/scores -H "Content-Type: application/json" -d '{"player":"ada","points":100}'
curl -s -X POST localhost:3000/scores -H "Content-Type: application/json" -d '{"player":"linus","points":250}'
curl -s -X POST localhost:3000/scores -H "Content-Type: application/json" -d '{"player":"grace","points":180}'
```

**Wait, why did my third request get blocked?** That's our own bouncer from the last feature doing its job. Five requests per ten seconds applies to *every* route, including the ones we're testing with. Wait 10 seconds between batches, or temporarily raise `LIMIT` in `ratelimit.js` while you experiment. Yes, we built a wall and then walked into it. Classic.

Now view the leaderboard:

```bash
curl -s localhost:3000/leaderboard
```

```json
[
  { "rank": 1, "player": "linus", "score": 250 },
  { "rank": 2, "player": "grace", "score": 180 },
  { "rank": 3, "player": "ada", "score": 100 }
]
```

Give Ada a big win and check where she lands:

```bash
curl -s -X POST localhost:3000/scores -H "Content-Type: application/json" -d '{"player":"ada","points":200}'
curl -s localhost:3000/leaderboard/ada
```

```json
{ "player": "ada", "rank": 1, "score": 300 }
```

Ada jumped from third to first, and we never wrote a single line of sorting code. Redis re-ordered everything the moment her score changed.

Peek inside Redis to confirm:

```
127.0.0.1:6379> ZREVRANGE leaderboard 0 -1 WITHSCORES
1) "ada"
2) "300"
3) "linus"
4) "250"
5) "grace"
6) "180"
```

One small detail: if two players have exactly the same score, Redis breaks the tie alphabetically. If you need "whoever got there first wins", you'd have to encode the time into the score, which is a fun puzzle for another day.

### Our finished project

Take a step back. In about 100 lines of code and one Redis server, we built:

- A **cache** that made a 500 ms endpoint answer in a few milliseconds
- A **rate limiter** that stops spammers without breaking a sweat
- A **leaderboard** that stays sorted on its own

Three different features, and Redis handled all of them with the same handful of commands you learned in Sections 3 and 4. That's the real superpower: it's not one trick, it's a small toolbox that fits a surprising number of problems.

## Persistence: will my data survive a crash?

Back in Section 1, I told you that data in RAM can vanish if the server crashes. RAM has the memory of a goldfish when the power goes out. So how do people trust Redis with anything important?

The answer is **persistence** (saving your in-memory data to disk, so it can be loaded back after a restart or crash). Redis gives you two ways to do it, and you can use either one, both, or neither.

![RDB vs AOF](/images/redis/rdb-vs-aof.svg)

### Option 1: RDB (snapshots)

**RDB** (Redis Database file) takes a **snapshot** (a full copy of everything in memory at one moment) and writes it to a single file called `dump.rdb`. Think of it as taking a photo of your desk every now and then.

When does it take the photo? By **rules** like "if at least 100 keys changed in the last 5 minutes". You can see yours with:

```
127.0.0.1:6379> CONFIG GET save
```

In recent Redis versions the defaults are roughly: snapshot if 1 key changed in the last hour, 100 in 5 minutes, or 10,000 in 1 minute.

You can also trigger one yourself:

```
127.0.0.1:6379> BGSAVE
Background saving started
```

`BGSAVE` (background save) makes Redis **fork** (create a copy of its own running process) and lets the copy write the file while the original keeps serving requests. There's also a plain `SAVE` command, but it freezes Redis until it finishes, so please never run it on a busy server unless you enjoy angry users.

- **Good:** the file is small and compact, restarts are fast, and it's perfect for backups.
- **Bad:** if Redis crashes between two snapshots, everything written since the last photo is gone. That could be minutes of data.

### Option 2: AOF (append-only file)

**AOF** (Append Only File) takes the opposite approach. Instead of photos, it keeps a **diary**: every command that changes data (`SET`, `INCR`, `ZADD`...) gets written at the end of a log file. On restart, Redis simply replays the diary from top to bottom and rebuilds everything.

AOF is **off by default**, and you turn it on with `appendonly yes`. How safe it is depends on one setting, `appendfsync`. (`fsync` is the operating system call that forces data to really be written to the physical disk, because normally the OS likes to keep it in a temporary buffer first.)

| `appendfsync` | What happens | Worst case on crash |
|---|---|---|
| `always` | Flush to disk after every command | Almost nothing lost, but slowest |
| `everysec` (default) | Flush once per second | About 1 second of writes |
| `no` | Let the OS decide when | Possibly many seconds |

Most people stay on `everysec`: a good balance between safety and speed.

One problem: a diary that never stops growing gets silly. If you ran `INCR counter` a million times, the log has a million lines, when one `SET counter 1000000` would say the same thing. So Redis occasionally does an **AOF rewrite** (rebuilding the log in the background, in its shortest possible form). It happens automatically, so you can mostly ignore it.

- **Good:** you lose at most about a second of data.
- **Bad:** the files are bigger, and restarts are slower because Redis has to replay the log.

### So which one should I use?

| | RDB | AOF |
|---|---|---|
| Data you might lose | Minutes | ~1 second |
| File size | Small | Larger |
| Restart speed | Fast | Slower |
| Best for | Backups, tolerable loss | Data you really care about |

My rule of thumb:

- **Using Redis only as a cache?** You may not need persistence at all. If the cache disappears, your app just refills it from the database (cache-aside, remember?). A cold cache is annoying, not a disaster.
- **Storing data you can't recreate** (sessions, queues, leaderboards)? Turn on **both**. When both are on, Redis uses the AOF on restart, because it's the more complete one.

One more thing: persistence is **not a backup**. If the disk dies, so does the file. Copy `dump.rdb` somewhere else on a schedule.

### Try it: watch data survive

Let's prove it. We'll recreate our container with AOF on and a **volume** (a storage area managed by Docker that lives outside the container, so it survives when the container is deleted).

First, remove the old container. This wipes the demo data from earlier, which is fine:

```bash
docker rm -f redis-demo
docker run -d --name redis-demo -p 6379:6379 \
  -v redis-data:/data \
  redis:7 redis-server --appendonly yes
```

- `-v redis-data:/data` connects a volume named `redis-data` to `/data`, the folder where Redis keeps its files.
- `redis-server --appendonly yes` starts Redis with the AOF switched on.

Check it's really on, then save something:

```bash
docker exec -it redis-demo redis-cli INFO persistence | grep aof_enabled
# aof_enabled:1

docker exec -it redis-demo redis-cli SET survivor "still here"
# OK
```

Now destroy the container completely and build a new one on the same volume:

```bash
docker stop redis-demo
docker rm redis-demo
docker run -d --name redis-demo -p 6379:6379 \
  -v redis-data:/data \
  redis:7 redis-server --appendonly yes

docker exec -it redis-demo redis-cli GET survivor
# "still here"
```

A brand new Redis, and the data walked right back in. 

I used `docker stop` (a polite shutdown, where Redis saves everything before exiting) on purpose. If you had pulled the plug with a hard kill within a second of that `SET`, the key could have been lost, which is exactly the `everysec` trade-off from the table above. Convenient little demo of the theory.

## When to use Redis (and when not to)

Redis is great, but it's not a hammer for every nail. After building the demo, here's how I decide.

### Good fits

- **Caching:** expensive queries or slow API calls that get read far more often than they change.
- **Counters and rate limits:** anything that goes "add 1, check the number, fast".
- **Leaderboards and rankings:** sorted sets were made for this.
- **Sessions:** short-lived data that many servers need to share.
- **Queues and real-time messaging:** lists, streams, and Pub/Sub.
- **Temporary data:** OTPs, tokens, "seen this already" checks. TTL does the cleanup for you.

### Bad fits

- **Your only database for important data.** Redis can persist (Section 6), but it's not built for complex queries, relationships between records, or huge datasets.
- **Big data.** RAM is expensive, so storing terabytes of old logs in Redis will hurt your wallet.
- **Anything that needs "find all users where age > 25 and city = London".** Redis looks things up by key, not by searching through contents. For that, a normal database is the right tool.

If you remember one sentence from this post, make it this: **Redis is the desk, not the library.** Put in it what you need fast, and keep the rest on the shelves.

## Pitfalls I wish someone had told me

### 1. Memory is not infinite

By default, Redis will keep accepting data until your machine runs out of RAM, and then the operating system may kill it. Not fun. You can set a cap with **maxmemory** (the most RAM Redis is allowed to use) and decide what happens when it fills up with an **eviction policy** (the rule for which keys get thrown out to make room):

```
127.0.0.1:6379> CONFIG SET maxmemory 100mb
OK
127.0.0.1:6379> CONFIG SET maxmemory-policy allkeys-lru
OK
```

| Policy | What it does when memory is full |
|---|---|
| `noeviction` (default) | Refuses new writes and returns errors |
| `allkeys-lru` | Deletes the **least recently used** keys (the ones nobody has touched for the longest time) |
| `allkeys-lfu` | Deletes the **least frequently used** keys |
| `volatile-lru` | Same as LRU, but only among keys that have a TTL |
| `volatile-ttl` | Deletes keys that are closest to expiring first |

For a **pure cache**, `allkeys-lru` is the usual choice: old data makes room for fresh data automatically. But careful. If you also store things you can't lose (like a leaderboard) in the same Redis, an eviction policy can delete them too. Use separate Redis instances for cache data and real data, or use a `volatile-*` policy and give only your cache keys a TTL.

### 2. Never run `KEYS *` on a real server

Remember `KEYS rate:*` from the rate limiter? It checks **every single key**, and since Redis runs commands one at a time (Section 1), everyone else waits until it finishes. On a database with millions of keys, that's a traffic jam. The safe alternative is `SCAN`, which walks through the keys in small batches:

```
127.0.0.1:6379> SCAN 0 MATCH rate:* COUNT 100
1) "0"
2) 1) "rate:::1"
```

The first number is a **cursor** (a bookmark that says where to continue). `0` means "start", and when Redis returns `0` again, you've seen everything. Other commands that can freeze Redis the same way: `FLUSHALL` on a huge dataset, and anything that works on a giant list or set in one go.

### 3. Huge values and "hot keys"

Single-threaded also means one slow command slows everyone. Storing a 50 MB blob in one key, or fetching a list with a million items at once, will block other clients. Keep values small, and break big things into smaller pieces.

### 4. The cache stampede

Imagine your most popular product page is cached with a 60-second TTL. The moment it expires, hundreds of requests arrive together, all see a cache miss, and all hit your database at once. That's a **cache stampede** (a crowd of requests rushing the database the instant a popular key expires). Two simple defences:

- Add **jitter** (a small random amount) to your TTLs, like `60 + Math.floor(Math.random() * 10)`, so keys don't all expire together.
- For truly hot keys, let only one request rebuild the cache while the others wait or use slightly old data.

### 5. Don't leave the door open

Redis's default setup is made for development, and it has **no password**. If you expose port 6379 to the internet, strangers can read your data, wipe it, or worse. This has happened to a lot of people. So:

- Don't publish the port to the public internet. Keep Redis on a private network.
- Set a password with `requirepass` (or, in Redis 6 and above, use **ACLs**, access control lists that give different users different permissions).
- On a managed service, make sure authentication and encryption are turned on.

Our Docker setup used `-p 6379:6379` for convenience on your own laptop. For anything public, don't copy it as it is.

## Recap

Let's zoom out. We started with "what even is Redis?" and ended up with a working API. Here's what we covered:

| Section | Big idea |
|---|---|
| What is Redis | An in-memory data store that sits in front of your database |
| Setup | Docker + `redis-cli` and your first `SET` / `GET` |
| Data types | Strings, hashes, lists, sets, and sorted sets |
| TTL | Keys can expire on their own |
| Project | Caching, a rate limiter, and a leaderboard |
| Persistence | RDB snapshots and the AOF diary |
| Trade-offs | Memory limits, eviction, and not leaving the door open |

And here's a cheat sheet to bookmark:

| I want to... | Use |
|---|---|
| Store or read a simple value | `SET` / `GET` |
| Count things safely | `INCR` |
| Store an object with fields | `HSET` / `HGETALL` |
| Make a queue | `RPUSH` + `LPOP` |
| Keep unique items | `SADD` / `SISMEMBER` |
| Rank things by score | `ZADD` / `ZREVRANGE` |
| Make a key expire | `SET ... EX` / `EXPIRE` |
| Check time left | `TTL` |
| Browse keys safely | `SCAN` (not `KEYS`) |

## Where to go next

You now know enough Redis to be dangerous (in a good way). Here are the next things I'd explore, roughly in this order:

1. **Pub/Sub** (publish/subscribe, where one program broadcasts messages and others listen): the simplest way to do real-time features like chat or notifications.
2. **Streams:** like a list, but built for event logs and reliable message processing, where multiple workers can share the load.
3. **Job queues:** tools like **BullMQ** (a Node.js library for background jobs, built on Redis) give you retries, delays, and scheduling without reinventing them.
4. **Redis in production:** for real traffic you'll meet **replication** (copies of your data on other servers for safety and read speed), **Sentinel** (an automatic failover watcher that promotes a copy when the main server dies), and **Cluster** (splitting data across several servers when one isn't enough). Or skip running it yourself and use a managed service from a cloud provider.
5. **Sliding-window rate limiting:** remember the weakness of our fixed window? Try building the better version with sorted sets.

The official documentation at [redis.io/docs](https://redis.io/docs) is genuinely good, and the **Redis University** courses are free if you like structured learning.

## Final thoughts

When I first heard about Redis, I thought it was some scary infrastructure thing for big companies. Turns out it's a dictionary with superpowers, and you can run it with one Docker command. Most of the "magic" is just a few commands, used in the right place.

So go build something. Cache a slow endpoint, rate-limit your side project, or make a leaderboard for a game with three players, all of whom are you. If it breaks, that's how you learn it. If it works, that's even better.

Thanks for reading. If this helped, share it with the friend who still thinks Redis is a type of dinosaur.

*The complete code for this post is on GitHub: [https://github.com/byte-curious/learning_redis].*

