# API best practice

ভালো API design-এর জন্য best practice।

---

## design principle

### ১. consistency
- ইউনিফর্ম URL স্ট্রাকচার
- ইউনিফর্ম রেসপন্স ফরম্যাট
- ইউনিফর্ম এরর হ্যান্ডলিং

### ২. simplicity
- ছোট, ফোকাসড এন্ডপয়েন্ট
- অতিরিক্ত নেস্টিং এড়বেন
- স্পষ্ট নামকরণ

### ৩. security
- HTTPS বাধ্যতামূলক
- authentication
- rate limiting
- input validation

---

## authentication

### API Key
```
Authorization: Bearer api_key_here
```

### JWT (JSON Web Token)
```
Authorization: Bearer eyJhbGciOiJIUzI1NiIs...
```

### OAuth 2.0
```
Authorization: Bearer access_token_here
```

---

## rate limiting

```
X-RateLimit-Limit: 1000
X-RateLimit-Remaining: 999
X-RateLimit-Reset: 1609459200
```

strategy:
- **IP-based** - প্রতি IP
- **User-based** - প্রতি ইউজার
- **Token-based** - প্রতি API Key

---

## validation

### input validation
```json
{
  "email": "john@example.com",  // ইমেইল ফরম্ট চেক
  "age": 25,                   // নাম্বার চেক
  "name": "John"                // রিকোয়ার্ড চেক
}
```

### error response
```json
{
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "Validation failed",
    "errors": [
      {
        "field": "email",
        "message": "Invalid email format"
      },
      {
        "field": "age",
        "message": "Must be at least 18"
      }
    ]
  }
}
```

---

## documentation

### endpoint documentation
```
GET /users

বর্ণনা: সব ইউজার লিস্ট করে

প্যারামিটার:
- page: পেজ নম্বর (default: 1)
- limit: আইটেম প্রতি পেজ (default: 10)

রেসপন্স:
{
  "data": [...],
  "meta": {...}
}
```

### sample request
```
curl -X GET https://api.example.com/users?page=1
```

---

## logging ও monitoring

### লগ করা উচিত
- রিকোয়েস্ট মেথড ও URL
- রেসপন্স স্ট্যাটাস
- রেসপন্স টাইম
- ইউজার ID (থাকলে)
- এরর স্ট্যাক ট্রেস

### metrics
- রিকোয়েস্ট কাউন্ট
- রেসপন্স টাইম
- এরর রেট
- এক্টিভ ইউজার

---

## caching

### HTTP ক্যাশ হেডার
```
Cache-Control: max-age=3600
ETag: "33a64df551425fcc55e4d42a148795d9f25f89d4"
```

### cache strategy
- **GET** - ক্যাশেবল
- **POST/PUT/PATCH/DELETE** - নন-ক্যাশেবল
- **ETag** - কন্ডিশনাল রিকোয়েস্ট

---

## versioning

### version management
- **semantic versioning** - version বাড়ালে breaking এড়বেন
- **strategic versioning** - dependency management
- **backward compatibility** - কিছু সময় support

---

## security best practice

### HTTPS
- সব API-তে HTTPS বাধ্যতামূলক
- SSL সার্টিফিকেট ভ্যালিড

### authentication
- JWT টোকেন এক্সপায়ারি সেট করুন
- রিফ্রেশ টোকেন ব্যবহার করুন

### ইনপুট স্যানিটাইজেশন
- SQL ইনজেকশন প্রতিরোধ
- XSS প্রতিরোধ
- CSRF প্রতিরোধ

---

## কী শিখবেন

- API design principle
- authentication strategy
- rate limiting
- validation ও error handling
- documentation
- logging ও monitoring
- security best practice
