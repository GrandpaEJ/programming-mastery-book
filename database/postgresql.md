# PostgreSQL (psql)

PostgreSQL হল বিশ্বের সবচেয়ে অ্যাডভান্সড ওপেন-সোর্স রিলেশনাল ডাটাবেস।

---

## কেন PostgreSQL?

- **ACID কমপ্লায়েন্স** - সম্পূর্ণ ট্রানজ্যাকশন সাপোর্ট
- **এক্সটেনসিবল** - কাস্টম ফাংশন ও ডাটা টাইপ
- **JSONB সাপোর্ট** - ডকুমেন্ট স্টোরেজ
- **ফুল-টেক্সট সার্চ** - বিল্ট-ইন
- **জিওস্প্যাশিয়াল** - PostGIS এর মাধ্যমে
- **উইন্ডো ফাংশন** - কমপ্লেক্স অ্যানালিটিক্স

---

## ডাটা টাইপ

```sql
-- নিউমেরিক
CREATE TABLE products (
    id SERIAL PRIMARY KEY,
    price DECIMAL(10, 2),      -- এক্সাক্ট প্রিসিশন
    quantity INTEGER,
    rating NUMERIC(3, 2)       -- 3 ডিজিট টোটাল, 2 দশমিকের পর
);

-- স্ট্রিং
CREATE TABLE users (
    id SERIAL PRIMARY KEY,
    username VARCHAR(50),      -- ভ্যারিয়েবল লেংথ
    bio TEXT,                  -- আনলিমিটেড লেংথ
    email CITEXT               -- কেস-ইনসেনসিটিভ
);

-- ডেট/টাইম
CREATE TABLE events (
    id SERIAL PRIMARY KEY,
    event_date DATE,
    event_timestamp TIMESTAMP,
    event_timestamptz TIMESTAMPTZ  -- টাইমজোন সহ
);

-- JSON
CREATE TABLE configs (
    id SERIAL PRIMARY KEY,
    config JSON,               -- টেক্সট-বেসড, স্লো
    config_jsonb JSONB        -- বাইনারি, ফাস্ট
);

-- অ্যারে
CREATE TABLE products (
    tags TEXT[],               -- স্ট্রিং অ্যারে
    prices NUMERIC[]          -- নাম্বার অ্যারে
);
```

---

## JSONB অপারেশন

```sql
-- টেবিল তৈরি
CREATE TABLE users (
    id SERIAL PRIMARY KEY,
    name VARCHAR(100),
    metadata JSONB
);

-- ডাটা ইনসার্ট
INSERT INTO users (name, metadata) VALUES
('John', '{"age": 30, "city": "NYC"}');

-- কোয়েরি
SELECT name, metadata->>'age' AS age
FROM users
WHERE (metadata->>'city') = 'NYC';

-- ইনডেক্স
CREATE INDEX idx_metadata_gin ON users USING GIN(metadata);

-- আপডেট
UPDATE users
SET metadata = jsonb_set(metadata, '{age}', '31')
WHERE id = 1;
```

---

## উইন্ডো ফাংশন

```sql
-- রানিং টোটাল
SELECT 
    product_id,
    sale_date,
    amount,
    SUM(amount) OVER (
        PARTITION BY product_id 
        ORDER BY sale_date
    ) AS running_total
FROM sales;

-- র্যাংকিং
SELECT 
    product_id,
    amount,
    ROW_NUMBER() OVER (
        ORDER BY amount DESC
    ) AS rank
FROM sales;
```

---

## ম্যাটেরিয়ালাইজড ভিউ

```sql
-- তৈরি (ক্যাশড কোয়েরি রেজাল্ট)
CREATE MATERIALIZED VIEW user_stats AS
SELECT 
    u.id,
    u.name,
    COUNT(p.id) AS post_count
FROM users u
LEFT JOIN posts p ON u.id = p.user_id
GROUP BY u.id, u.name;

-- কোয়েরি (ফাস্ট!)
SELECT * FROM user_stats WHERE post_count > 10;

-- রিফ্রেশ
REFRESH MATERIALIZED VIEW user_stats;
```

---

## কানেকশন উদাহরণ

```javascript
// JavaScript (node-postgres/pg)
const { Pool } = require('pg');

const pool = new Pool({
    host: 'localhost',
    port: 5432,
    database: 'mydb',
    user: 'postgres',
    password: 'password',
});

const users = await pool.query('SELECT * FROM users');
```

```python
# Python (psycopg2)
import psycopg2

conn = psycopg2.connect(
    host='localhost',
    database='mydb',
    user='postgres',
    password='password'
)
cursor = conn.cursor()
cursor.execute('SELECT * FROM users')
```

```go
// Go (pgx)
import "github.com/jackc/pgx/v5"

conn, _ := pgx.Connect(context.Background(), 
    "postgres://postgres:password@localhost:5432/mydb")
```

```rust
// Rust (tokio-postgres)
use tokio_postgres::NoTls;

let (client, connection) = tokio_postgres::connect(
    "host=localhost user=postgres password=password dbname=mydb",
    NoTls,
).await?;
```

---

## কী শিখবেন

- ডাটা টাইপ সিলেকশন
- JSONB কোয়েরি
- উইন্ডো ফাংশন
- ইনডেক্সিং স্ট্র্যাটেজি
- ট্রানজ্যাকশন ম্যানেজমেন্ট
