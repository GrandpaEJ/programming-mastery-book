# ডাটাবেস ডিজাইন

ভালো ডাটাবেস ডিজাইন অ্যাপ্লিকেশনের ভিত্তি।

---

## ডিজাইন প্রসেস

### ১. রিকোয়ারমেন্ট বিশ্লেষণ
- কি ডাটা সংরক্ষণ করবেন?
- কত ডাটা থাকবে?
- কিভাবে অ্যাক্সেস হবে?
- স্কেলিং কত দরকার?

### ২. এন্টিটি আইডেন্টিফাই
- মূল অবজেক্ট খুঁজুন
- রিলেশনশিপ বোঝুন
- অ্যাট্রিবিউট লিস্ট করুন

### ৩. স্কিমা ডিজাইন
- টেবিল তৈরি
- কলাম ডিফাইন
- রিলেশনশিপ সেট করুন
- নরমালাইজ করুন

### ৪. অপ্টিমাইজ
- ইনডেক্স যোগ করুন
- কোয়েরি অপ্টিমাইজ করুন
- পারফরম্যান্স টেস্ট করুন

---

## এন্টিটি রিলেশনশিপ (ER)

### ওয়ান-টু-ওয়ান (1:1)
```
User → Profile
প্রতি ইউজারের এক প্রোফাইল
```

### ওয়ান-টু-ম্যানি (1:N)
```
User → Posts
প্রতি ইউজারের একাধিক পোস্ট
```

### ম্যানি-টু-ম্যানি (N:N)
```
Users ← → Posts ← → Tags
পোস্টে একাধিক ট্যাগ, ট্যাগে একাধিক পোস্ট
```

---

## টেবিল ডিজাইন উদাহরণ

### ইউজার টেবিল
```sql
CREATE TABLE users (
    id INTEGER PRIMARY KEY,
    email VARCHAR(255) UNIQUE NOT NULL,
    password_hash VARCHAR(255) NOT NULL,
    name VARCHAR(100) NOT NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

### পোস্ট টেবিল
```sql
CREATE TABLE posts (
    id INTEGER PRIMARY KEY,
    user_id INTEGER NOT NULL,
    title VARCHAR(255) NOT NULL,
    content TEXT,
    status VARCHAR(20) DEFAULT 'draft',
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (user_id) REFERENCES users(id)
);
```

### ট্যাগ টেবিল
```sql
CREATE TABLE tags (
    id INTEGER PRIMARY KEY,
    name VARCHAR(50) UNIQUE NOT NULL
);

CREATE TABLE post_tags (
    post_id INTEGER,
    tag_id INTEGER,
    PRIMARY KEY (post_id, tag_id),
    FOREIGN KEY (post_id) REFERENCES posts(id),
    FOREIGN KEY (tag_id) REFERENCES tags(id)
);
```

---

## কলাম ডাটা টাইপ সিলেকশন

### টেক্সট
- **VARCHAR(n)** - ভ্যারিয়েবল লেংথ
- **TEXT** - আনলিমিটেড লেংথ
- **CHAR(n)** - ফিক্সড লেংথ

### নাম্বার
- **INTEGER** - পূর্ণসংখ্যা
- **DECIMAL(p,s)** - দশমিক (প্রিসিশন)
- **FLOAT** - আনুমানিক
- **SERIAL** - অটো ইনক্রিমেন্ট

### ডেট/টাইম
- **DATE** - তারিখ
- **TIME** - সময়
- **TIMESTAMP** - তারিখ ও সময়
- **TIMESTAMPTZ** - টাইমজোন সহ

### বুলিয়ন
- **BOOLEAN** - true/false

---

## কনস্ট্রেইন্ট

### PRIMARY KEY
- ইউনিক আইডেন্টিফায়ার
- প্রতি টেবিলে একটি
- অটো ইনডেক্স

### FOREIGN KEY
- রিলেশনশিপ রেফারেন্স
- ইন্টিগ্রিটি বজায় রাখে
- ক্যাসকেড ডিলিট সেট করা যায়

### UNIQUE
- ডুপ্লিকেট প্রতিরোধ
- মাল্টিপল কলামে সম্ভব

### NOT NULL
- খালি মান নিষিদ্ধ
- ডাটা ইন্টিগ্রিটি

### DEFAULT
- ডিফল্ট মান
- অটো সেট হয়

---

## ইনডেক্সিং স্ট্র্যাটেজি

### কখন ইনডেক্স দরকার
- WHERE ক্লজে ব্যবহৃত কলাম
- JOIN কন্ডিশন
- ORDER BY কলাম
- ইউনিক কনস্ট্রেইন্ট

### কখন ইনডেক্স এড়বেন না
- ছোট টেবিল (< 1000 রো)
- ফ্রিকোয়েন্ট আপডেট
- লো কার্ডিনালিটি কলাম

---

## ডিজাইন বেস্ট প্র্যাকটিস

### নামকরণ
- ছোট, স্পষ্ট নাম
- স্নেক কেস বা কেবাব কেস
- টেবিল: plural (users, posts)
- কলাম: singular (user_id, post_title)

### কমেন্ট
- টেবিল ও কলামে কমেন্ট দিন
- পারপাস বোঝান
- রক্ষণ সহজ

### টাইমস্ট্যাম্প
- created_at যোগ করুন
- updated_at যোগ করুন
- deleted_at (soft delete) বিবেচনা করুন

---

## কী শিখবেন

- এন্টিটি রিলেশনশিপ
- ডাটা টাইপ সিলেকশন
- কনস্ট্রেইন্ট ব্যবহার
- ইনডেক্সিং স্ট্র্যাটেজি
- নরমালাইজেশন
