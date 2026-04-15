# Redis - In-Memory Data Store

Redis হল বিশ্বের সবচেয়ে ফাস্ট ইন-মেমোরি ডাটা স্টোর।

---

## কেন Redis?

- **blazing fast** - sub-millisecond response
- **rich data structure** - Strings, Lists, Sets, Hashes, Sorted Sets
- **persistence** - RDB snapshot, AOF logging
- **replication** - master-slave
- **clustering** - horizontal scaling
- **Pub/Sub** - real-time messaging

---

## কখন ব্যবহার করবেন

- **caching** - frequently access করা data
- **session storage** - user session
- **rate limiting** - API rate limit
- **real-time leaderboard** - Sorted Sets
- **Pub/Sub** - real-time notification
- **job queue** - task queue
- **counter** - analytics counter

---

## data structure

```javascript
// STRING - basic key-value
await redis.set('user:123:name', 'John');
await redis.set('counter', 100);
await redis.incr('counter');  // 101
await redis.incrby('counter', 10);  // 111

// TTL সহ
await redis.set('session:abc', 'data', 'EX', 3600);  // 1 hour
await redis.ttl('session:abc');  // বাকি TTL দেখুন

// HASH - object-style
await redis.hset('user:123', {
    name: 'John',
    email: 'john@example.com',
    age: 30
});
const user = await redis.hgetall('user:123');
await redis.hget('user:123', 'name');  // 'John'

// LIST - অর্ডারড কালেকশন
await redis.rpush('tasks', 'task1', 'task2', 'task3');
await redis.lrange('tasks', 0, -1);  // সব
await redis.lpop('tasks');  // সামনে থেকে রিমুভ (FIFO)

// SET - ইউনিক কালেকশন
await redis.sadd('tags', 'javascript', 'node', 'database');
await redis.smembers('tags');  // সব মেম্বার
await redis.sismember('tags', 'javascript');  // true

// Sorted Set - লিডারবোর্ড
await redis.zadd('leaderboard', 100, 'user1');
await redis.zadd('leaderboard', 200, 'user2');
await redis.zrevrange('leaderboard', 0, -1);  // ডিসেন্ডিং
await redis.zscore('leaderboard', 'user2');  // 200
await redis.zincrby('leaderboard', 50, 'user1');  // 150
```

---

## কানেকশন উদাহরণ

```javascript
// JavaScript (ioredis)
const Redis = require('ioredis');
const redis = new Redis();
```

```python
# Python (redis-py)
import redis

r = redis.Redis(host='localhost', port=6379, decode_responses=True)
```

```go
// Go (go-redis)
import "github.com/redis/go-redis/v9"

rdb := redis.NewClient(&redis.Options{
    Addr: "localhost:6379",
})
```

```rust
// Rust (redis-rs)
use redis::Client;

let client = redis::Client::open("redis://127.0.0.1/")?;
```

---

## সাধারণ প্যাটার্ন

```javascript
// ক্যাশিং প্যাটার্ন
async function getUserWithCache(id) {
    const cached = await redis.get(`user:${id}`);
    if (cached) return JSON.parse(cached);
    
    const user = await db.getUser(id);
    await redis.setex(`user:${id}`, 3600, JSON.stringify(user));  // 1 ঘন্টা TTL
    return user;
}

// রেট লিমিটিং
async function rateLimit(userId) {
    const key = `rate:${userId}`;
    const count = await redis.incr(key);
    if (count === 1) {
        await redis.expire(key, 60);  // 1 মিনিট
    }
    return count <= 10;  // 10 রিকোয়েস্ট প্রতি মিনিট
}
```

---

## কী শিখবেন

- ডাটা স্ট্রাকচার সিলেকশন
- TTL ম্যানেজমেন্ট
- ক্যাশিং স্ট্র্যাটেজি
- রেট লিমিটিং
- Pub/Sub প্যাটার্ন
