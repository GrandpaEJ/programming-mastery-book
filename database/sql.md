# SQL বেসিকস

SQL (Structured Query Language) হল রিলেশনাল ডাটাবেসে ডাটা ম্যানেজ করার জন্য স্ট্যান্ডার্ড ভাষা।

---

## ACID প্রপার্টিজ

| প্রপার্টি | বর্ণনা | কেন গুরুত্বপূর্ণ |
|----------|---------|----------------|
| **Atomicity** | সব অথবা কিছুই না | ট্রানজ্যাকশন সম্পূর্ণ হবে অথবা একদমই হবে না |
| **Consistency** | ভ্যালিড স্টেট থেকে ভ্যালিড স্টেট | ডাটা ইন্টিগ্রিটি সবসময় বজায় থাকে |
| **Isolation** | কনকারেন্ট ট্রানজ্যাকশন ইন্টারফার করে না | রেস কন্ডিশন প্রতিরোধ করে |
| **Durability** | কমিট করা ডাটা ক্র্যাশেও বাঁচে | পাওয়ার ফেইলে ডাটা লস হয় না |

---

## ট্রানজ্যাকশন আইসোলেশন লেভেল

| লেভেল | Dirty Reads | Non-repeatable Reads | Phantom Reads | ব্যবহার |
|-------|-------------|---------------------|---------------|---------|
| **READ UNCOMMITTED** | সম্ভব | সম্ভব | সম্ভব | খুব কম ব্যবহার |
| **READ COMMITTED** | না | সম্ভব | সম্ভব | অনেক DB-তে ডিফল্ট |
| **REPEATABLE READ** | না | না | সম্ভব | MySQL-এ ডিফল্ট |
| **SERIALIZABLE** | না | না | না | সবচেয়ে কঠোর, স্লো |

```sql
-- আইসোলেশন লেভেল সেট করা
SET TRANSACTION ISOLATION LEVEL READ COMMITTED;

BEGIN TRANSACTION;
-- আপনার অপারেশন
COMMIT;
-- অথবা
ROLLBACK;
```

---

## indexing

**কখন index ব্যবহার করবেন:**
- WHERE ক্লজে থাকা কলাম
- JOIN কন্ডিশন
- ORDER BY কলাম
- ফরেন কি

**index type:**
- **B-tree** (ডিফল্ট, ইকুয়ালিটি ও রেঞ্জের জন্য)
- **Hash** (শুধু ইকুয়ালিটি, খুব ফাস্ট)
- **GiST** (জিওস্প্যাশিয়াল, ফুল-টেক্সট)
- **GIN** (ফুল-টেক্সট সার্চ, অ্যারে, JSONB)

```sql
-- index তৈরি
CREATE INDEX idx_users_email ON users(email);
CREATE INDEX idx_posts_user_id ON posts(user_id);

-- composite index (order matter!)
CREATE INDEX idx_orders_user_date ON orders(user_id, created_at);

-- partial index (শুধু subset data-য়)
CREATE INDEX idx_active_users ON users(email) WHERE active = true;

-- unique index
CREATE UNIQUE INDEX idx_users_email_unique ON users(email);

-- JSONB-এর জন্য GIN index
CREATE INDEX idx_posts_tags ON posts USING GIN(tags);

-- concurrent index তৈরি (table lock করে না)
CREATE INDEX CONCURRENTLY idx_large_table_col ON large_table(col);
```

---

## JOIN type

```sql
-- INNER JOIN - শুধু ম্যাচিং রো
SELECT u.name, p.title
FROM users u
INNER JOIN posts p ON u.id = p.user_id;

-- LEFT JOIN - বাম পাশ থেকে সব, ডান পাশ থেকে ম্যাচ
SELECT u.name, p.title
FROM users u
LEFT JOIN posts p ON u.id = p.user_id;

-- RIGHT JOIN - ডান পাশ থেকে সব, বাম পাশ থেকে ম্যাচ
SELECT u.name, p.title
FROM users u
RIGHT JOIN posts p ON u.id = p.user_id;

-- FULL OUTER JOIN - দুই পাশ থেকেই সব
SELECT u.name, p.title
FROM users u
FULL OUTER JOIN posts p ON u.id = p.user_id;
```

---

## বেসিক CRUD অপারেশন

```sql
-- CREATE (INSERT)
INSERT INTO users (name, email, age) 
VALUES ('John Doe', 'john@example.com', 30);

-- READ (SELECT)
SELECT * FROM users;
SELECT * FROM users WHERE age > 25;
SELECT name, email FROM users WHERE id = 1;

-- UPDATE
UPDATE users SET age = 31 WHERE id = 1;
UPDATE users SET age = age + 1 WHERE email = 'john@example.com';

-- DELETE
DELETE FROM users WHERE id = 1;
DELETE FROM users WHERE active = false;
```

---

## কীওয়ার্ড সামারি

- **SELECT** - ডাটা পড়া
- **INSERT** - নতুন ডাটা যোগ
- **UPDATE** - ডাটা আপডেট
- **DELETE** - ডাটা মুছে ফেলা
- **WHERE** - ফিল্টারিং
- **JOIN** - টেবিল যোগ
- **GROUP BY** - গ্রুপিং
- **ORDER BY** - সর্টিং
- **LIMIT** - ফলাফল সীমিত
