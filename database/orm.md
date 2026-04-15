# ORM vs Query Builder vs Raw SQL

ডাটাবেসের সাথে কাজ করার তিনটি মূল উপায়।

---

## তুলনা

| অ্যাপ্রোচ | অ্যাবস্ট্রাকশন লেভেল | পারফরম্যান্স | টাইপ সেফটি | লার্নিং কার্ভ |
|----------|------------------|-------------|-------------|----------------|
| **ORM** | হাই | মিডিয়াম | হাই (TS/Rust) | মিডিয়াম |
| **Query Builder** | মিডিয়াম | হাই | মিডিয়াম | লো |
| **Raw SQL** | লো | খুব হাই | না (টাইপড না হলে) | লো |

---

## ORM (Object-Relational Mapping)

### বৈশিষ্ট্য
- টেবিল থেকে ক্লাস/স্ট্রাক্টে ম্যাপ
- অটোমেটিক রিলেশনশিপ হ্যান্ডলিং
- ডাটাবেস-অ্যাগনস্টিক (বেশিরভাগ)
- বেশি অ্যাবস্ট্রাকশন, কম কন্ট্রোল
- বিল্ট-ইন মাইগ্রেশন

### কখন ব্যবহার করবেন
- র্যাপিড ডেভেলপমেন্ট
- কমপ্লেক্স রিলেশনশিপ
- টাইপ সেফটি ম্যাটার
- টিম OOP পছন্দ করে

| ল্যাঙ্গুয়েজ | ORM |
|----------|-----|
| **JavaScript** | Prisma, Sequelize, TypeORM, MikroORM |
| **Python** | SQLAlchemy, Django ORM, Tortoise ORM |
| **Go** | GORM, Ent, Bun |
| **Rust** | Diesel, SeaORM, sqlx (semi-ORM) |

---

## Query Builder

### বৈশিষ্ট্য
- প্রোগ্রাম্যাটিকভাবে SQL বিল্ড
- ORM-এর চেয়ে বেশি কন্ট্রোল
- এখনও ডাটাবেস-অ্যাগনস্টিক
- কমপ্লেক্স কোয়েরির জন্য ভালো
- অপ্টিমাইজ করা সহজ

### কখন ব্যবহার করবেন
- ORM-এর চেয়ে বেশি কন্ট্রোল দরকার
- কমপ্লেক্স কোয়েরি
- পারফরম্যান্স অপ্টিমাইজেশন
- Raw SQL থেকে মাইগ্রেশন

| ল্যাঙ্গুয়েজ | Query Builder |
|----------|---------------|
| **JavaScript** | Knex.js, Kysely |
| **Python** | SQLAlchemy Core, Peewee, databases |
| **Go** | Squirrel |
| **Rust** | Diesel (query builder), sqlx |

---

## Raw SQL

### বৈশিষ্ট্য
- সরাসরি SQL লেখা
- সবচেয়ে বেশি কন্ট্রোল
- সবচেয়ে ভালো পারফরম্যান্স
- ডাটাবেস-স্পেসিফিক
- টাইপ সেফটি নেই (টাইপড না হলে)

### কখন ব্যবহার করবেন
- ম্যাক্সিমাম পারফরম্যান্স দরকার
- ডাটাবেস-স্পেসিফিক ফিচার
- সিম্পল CRUD
- SQL এক্সপার্ট

---

## উদাহরণ

### Prisma (JavaScript ORM)
```javascript
// Schema
model User {
    id    Int     @id @default(autoincrement())
    email String  @unique
    name  String?
    posts Post[]
}

// Usage
const user = await prisma.user.create({
    data: {
        email: 'john@example.com',
        name: 'John',
        posts: {
            create: { title: 'Hello' }
        }
    }
});
```

### Knex.js (JavaScript Query Builder)
```javascript
const users = await knex('users')
    .select('name', 'email')
    .where('age', '>', 25)
    .orderBy('created_at', 'desc')
    .limit(10);
```

### Raw SQL
```javascript
const users = await pool.query(`
    SELECT name, email 
    FROM users 
    WHERE age > $1 
    ORDER BY created_at DESC 
    LIMIT 10
`, [25]);
```

---

## কী শিখবেন

- প্রতিটি অ্যাপ্রোচের ট্রেড-অফ
- ইউজ কেস অনুযায়ী সিলেকশন
- পারফরম্যান্স কন্সিডারেশন
- টিম প্রেফারেন্স ম্যাচিং
