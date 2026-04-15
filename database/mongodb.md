# MongoDB (mongo)

MongoDB হল বিশ্বের সবচেয়ে জনপ্রিয় ডকুমেন্ট ডাটাবেস।

---

## কেন MongoDB?

- **flexible schema** - predefined structure নেই
- **horizontal scaling** - easy sharding
- **rich query** - powerful aggregation
- **geospatial** - built-in location query
- **change streams** - real-time update

---

## data model

```javascript
{
    _id: ObjectId("507f1f77bcf86cd799439011"),
    name: "John Doe",
    email: "john@example.com",
    age: 30,
    address: {
        city: "New York",
        state: "NY"
    },
    posts: [
        { title: "First Post", tags: ["intro", "hello"] }
    ],
    roles: ["user", "admin"],
    isActive: true
}
```

---

## CRUD operation

```javascript
// CREATE
await User.create({
    name: 'John Doe',
    email: 'john@example.com',
    age: 30
});

// READ
const users = await User.find({ isActive: true });
const user = await User.findOne({ email: 'john@example.com' });
const user = await User.findById('507f1f77bcf86cd799439011');

// UPDATE
await User.updateOne(
    { email: 'john@example.com' },
    { $set: { age: 31 } }
);

await User.updateOne(
    { email: 'john@example.com' },
    { $push: { roles: 'admin' } }  // অ্যারেতে যোগ
);

// DELETE
await User.deleteOne({ email: 'john@example.com' });
await User.deleteMany({ isActive: false });
```

---

## অ্যাগ্রিগেশন

```javascript
const results = await User.aggregate([
    // ফিল্টার
    { $match: { isActive: true } },
    
    // গ্রুপ
    { 
        $group: {
            _id: '$address.city',
            totalUsers: { $sum: 1 },
            avgAge: { $avg: '$age' }
        }
    },
    
    // সর্ট
    { $sort: { totalUsers: -1 } },
    
    // লিমিট
    { $limit: 10 }
]);
```

---

## ইনডেক্সিং

```javascript
// সিঙ্গেল ফিল্ড
await User.createIndex({ email: 1 });

// কম্পাউন্ড
await User.createIndex({ 'address.city': 1, age: -1 });

// টেক্সট ইনডেক্স
await User.createIndex({ name: 'text', bio: 'text' });

// জিওস্প্যাশিয়াল
await User.createIndex({ location: '2dsphere' });

// ইউনিক
await User.createIndex({ email: 1 }, { unique: true });

// TTL (অটো ডিলিট)
await Session.createIndex({ createdAt: 1 }, { expireAfterSeconds: 3600 });
```

---

## কানেকশন উদাহরণ

```javascript
// JavaScript (Mongoose)
const mongoose = require('mongoose');
mongoose.connect('mongodb://localhost:27017/myapp');
```

```python
# Python (PyMongo)
from pymongo import MongoClient

client = MongoClient('mongodb://localhost:27017/')
db = client['myapp']
```

```go
// Go (mongo-driver)
import "go.mongodb.org/mongo-driver/mongo"

client, _ := mongo.Connect(context.Background(), 
    options.Client().ApplyURI("mongodb://localhost:27017"))
```

```rust
// Rust (mongodb)
use mongodb::Client;

let client = Client::with_uri_str("mongodb://localhost:27017").await?;
```

---

## কী শিখবেন

- ডকুমেন্ট স্ট্রাকচার ডিজাইন
- অ্যাগ্রিগেশন পাইপলাইন
- ইনডেক্সিং স্ট্র্যাটেজি
- চেঞ্জ স্ট্রিমস
- শার্ডিং ও রেপ্লিকেশন
