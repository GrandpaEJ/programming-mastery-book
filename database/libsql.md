# libSQL - SQLite for the Edge

libSQL হল SQLite-এর একটি ফর্ক যা মডার্ন অ্যাপ্লিকেশনের জন্য ডিজাইন করা।

---

## কেন libSQL?

- **SQLite কম্প্যাটিবিলিটি** - ড্রপ-ইন রিপ্লেসমেন্ট
- **এজ ডিপ্লয়মেন্ট** - এজ ফাংশন ও ব্রাউজারে রান
- **রেপ্লিকেশন** - মাল্টি-রিজিয়ন রেপ্লিকেশন
- **HTTP API** - HTTP এর মাধ্যমে কোয়েরি
- **WASM সাপোর্ট** - WebAssembly-এ রান
- **জিরো কনফিগারেশন** - সার্ভার সেটআপ দরকার নেই

---

## কখন ব্যবহার করবেন

- **এজ কম্পিউটিং** - এজ ফাংশন
- **সার্ভারলেস** - ফাংশন সহ স্টেট
- **অফলাইন-ফার্স্ট** - লোকাল স্টোরেজ সহ সিঙ্ক
- **মোবাইল অ্যাপ** - লোকাল ডাটাবেস
- **ব্রাউজার অ্যাপ** - ক্লায়েন্ট-সাইড ডাটাবেস

---

## বেসিক অপারেশন

```javascript
// JavaScript (libsql client)
import { createClient } from '@libsql/client';

const client = createClient({
    url: process.env.TURSO_DATABASE_URL,
    authToken: process.env.TURSO_AUTH_TOKEN,
});

// টেবিল তৈরি
await client.execute(`
    CREATE TABLE IF NOT EXISTS users (
        id INTEGER PRIMARY KEY AUTOINCREMENT,
        name TEXT NOT NULL,
        email TEXT UNIQUE NOT NULL,
        age INTEGER
    )
`);

// ইনসার্ট
await client.execute({
    sql: 'INSERT INTO users (name, email, age) VALUES (?, ?, ?)',
    args: ['John Doe', 'john@example.com', 30]
});

// সিলেক্ট
const result = await client.execute('SELECT * FROM users WHERE age > ?', [25]);
console.log(result.rows);

// ট্রানজ্যাকশন
await client.transaction(async (tx) => {
    await tx.execute('INSERT INTO users (name, email) VALUES (?, ?)', ['Jane', 'jane@example.com']);
    await tx.execute('INSERT INTO accounts (user_id, balance) VALUES (?, ?)', [lastInsertRowId, 100]);
});
```

---

## কানেকশন উদাহরণ

```python
# Python (libsql)
import libsql

# লোকাল ফাইল
conn = libsql.connect('local.db')

# রিমোট Turso ডাটাবেস
conn = libsql.connect(
    'libsql://your-db.turso.io',
    auth_token='your-token'
)

cursor = conn.cursor()
cursor.execute('SELECT * FROM users')
users = cursor.fetchall()
```

```go
// Go (modernc.org/sqlite)
import _ "modernc.org/sqlite"

db, err := sql.Open("sqlite", "local.db")
rows, err := db.Query('SELECT * FROM users WHERE age > ?', 25)
```

```rust
// Rust (rusqlite)
use rusqlite::Connection;

let conn = Connection::open("local.db")?;
let users = conn.query_map("SELECT * FROM users", [], |row| {
    Ok(User { id: row.get(0)?, name: row.get(1)? })
})?;
```

---

## সুবিধা

- লোকাল ডেভেলপমেন্ট
- ক্লাউডে সহজে ডিপ্লয়
- অটো সিঙ্ক
- অফলাইন সাপোর্ট

---

## কী শিখবেন

- লোকাল ডাটাবেস সেটআপ
- Turso ক্লাউড ইন্টিগ্রেশন
- অফলাইন সিঙ্ক
- এজ ফাংশন ইন্টিগ্রেশন
