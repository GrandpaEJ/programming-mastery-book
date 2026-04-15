# REST API ডিজাইন

REST হল ওয়েব API ডিজাইনের সবচেয়ে জনপ্রিয় আর্কিটেকচার।

---

## REST কী?

**REST** = Representational State Transfer

মূল নীতি:
- **Stateless** - প্রতিটি রিকোয়েস্ট স্বাধীন
- **Resource-based** - URL রিসোর্স বোঝায়
- **Standard methods** - HTTP মেথড ব্যবহার
- **Stateless** - সার্ভারে ক্লায়েন্ট স্টেট রাখে না

---

## HTTP মেথড

| মেথড | কাজ | ইডেমপোটেন্ট |
|--------|-----|-------------|
| **GET** | ডাটা পড়া | সেফ, ক্যাশেবল |
| **POST** | নতুন তৈরি | সেফ, নন-ক্যাশেবল |
| **PUT** | পুরো আপডেট | সেফ, নন-ক্যাশেবল |
| **PATCH** | আংশিক আপডেট | সেফ, নন-ক্যাশেবল |
| **DELETE** | ডিলিট | সেফ, নন-ক্যাশেবল |

---

## URL ডিজাইন

### রিসোর্স-বেসড URL

```
ভালো:
GET /users
GET /users/123
POST /users
PUT /users/123
DELETE /users/123

খারাপ:
GET /getUsers
GET /user?id=123
POST /createUser
PUT /updateUser
DELETE /removeUser
```

### নেস্টেড রিসোর্স

```
GET /users/123/posts
GET /users/123/posts/456/comments
POST /users/123/posts
```

### কোয়েরি প্যারামিটার

```
GET /users?page=1&limit=10&sort=name
GET /posts?category=tech&author=123
```

---

## স্ট্যাটাস কোড

### সফল (2xx)

| কোড | অর্থ |
|-----|------|
| **200 OK** | সফল |
| **201 Created** | তৈরি হয়েছে |
| **204 No Content** | সফল, কন্টেন্ট নেই |

### ক্লায়েন্ট এরর (4xx)

| কোড | অর্থ |
|-----|------|
| **400 Bad Request** | ইনভ্যালিড রিকোয়েস্ট |
| **401 Unauthorized** | অথেন্টিকেশন দরকার |
| **403 Forbidden** | পারমিশন নেই |
| **404 Not Found** | রিসোর্স পাওয়া যায়নি |
| **409 Conflict** | কনফ্লিক্ট |
| **422 Unprocessable** | সিম্যান্টিক এরর |
| **429 Too Many Requests** | রেট লিমিট |

### সার্ভার এরর (5xx)

| কোড | অর্থ |
|-----|------|
| **500 Internal Server** | সার্ভার এরর |
| **502 Bad Gateway** | গেটওয়ে এরর |
| **503 Service Unavailable** | সার্ভিস ডাউন |

---

## রেসপন্স ফরম্যাট

### সফল রেসপন্স

```json
{
  "data": {
    "id": 1,
    "name": "John Doe",
    "email": "john@example.com"
  },
  "meta": {
    "page": 1,
    "limit": 10,
    "total": 100
  }
}
```

### এরর রেসপন্স

```json
{
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "Invalid email format",
    "details": {
      "field": "email",
      "value": "invalid-email"
    }
  }
}
```

---

## ভার্সনিং

```
/api/v1/users
/api/v2/users
```

- **ভার্সন নম্বর** URL-এ থাকে
- **ব্রেকিং চেঞ্জ** ভার্সন বাড়ালে
- **ব্যাকওয়ার্ড কম্প্যাটিবিল** কিছু সময় রাখা ভালো

---

## প্যাগিনেশন

```
GET /users?page=1&limit=10
GET /users?page=2&limit=10
```

রেসপন্স:
```json
{
  "data": [...],
  "meta": {
    "page": 1,
    "limit": 10,
    "total": 100,
    "totalPages": 10
  },
  "links": {
    "self": "/users?page=1",
    "next": "/users?page=2",
    "prev": null
  }
}
```

---

## ফিল্টারিং ও সর্টিং

```
GET /users?status=active&sort=name,asc
GET /posts?category=tech&sort=date,desc
```

---

## কী শিখবেন

- REST নীতি
- HTTP মেথড ব্যবহার
- URL ডিজাইন
- স্ট্যাটাস কোড
- রেসপন্স ফরম্যাট
- প্যাগিনেশন ও ফিল্টারিং
