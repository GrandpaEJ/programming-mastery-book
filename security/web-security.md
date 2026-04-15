# ওয়েব সিকিউরিটি

ওয়েব অ্যাপ্লিকেশন সিকিউরিটি মূল ধারণা।

---

## সাধারণ ভালনাসিটি

### OWASP Top 10

| ভালনাসিটি | বর্ণনা |
|------------|---------|
| **Injection** | SQL, NoSQL ইনজেকশন |
| **Broken Auth** - দুর্বল অথেন্টিকেশন |
| **XSS** - ক্রস-সাইট স্ক্রিপ্টিং |
| **Broken Access Control** - অননুমোদিত অ্যাক্সেস |
| **Security Misconfig** - কনফিগ এরর |
| **XSS** - সংবেদনশীল ডাটা এক্সপোজার |
| **XSS** - ক্রস-সাইট রিকোয়েস্ট ফরজারি |
| **XSS** - সফটওয়্‌যার ও ডাটা ইন্টেগ্রিটি ফেইল |
| **XSS** - সিকিউরিটি লগিং ও মনিটরিং ফেইল |
| **XSS** - SSRF |

---

## SQL ইনজেকশন

### সমস্যা
```javascript
// ভালনারেবল
const query = `SELECT * FROM users WHERE email = '${email}'`;
// email = "' OR '1'='1"
// ফলাফল: সব ইউজার এক্সপোজড
```

### সমাধান
```javascript
// প্যারামিটারাইজড কোয়েরি
const query = 'SELECT * FROM users WHERE email = $1';
const result = await pool.query(query, [email]);
```

---

## XSS (Cross-Site Scripting)

### সমস্যা
```javascript
// ভালনারেবল
const html = `<div>${userInput}</div>`;
// userInput = "<script>alert('XSS')</script>"
// ফলাফল: ম্যালিসিয়াস স্ক্রিপ্ট এক্সিকিউট
```

### সমাধান
```javascript
// এস্কেপ ইনপুট
const escaped = escapeHtml(userInput);
const html = `<div>${escaped}</div>`;

// অথবা ফ্রেমওয়ার্ক ব্যবহার
// React, Vue অটো এস্কেপ করে
```

---

## CSRF (Cross-Site Request Forgery)

### সমস্যা
- ইউজার অজান্তে একশন এক্সিকিউট
- ম্যালিসিয়াস সাইট থেকে রিকোয়েস্ট

### সমাধান
```javascript
// CSRF টোকেন
app.use(csrf());

app.post('/transfer', (req, res) => {
    if (!req.csrfToken()) {
        return res.status(403).send('Invalid CSRF token');
    }
    // প্রসেস ট্রান্সফার
});
```

---

## সিকিউরিটি হেডার

```javascript
// সিকিউরিটি হেডার সেট
app.use(helmet());

// ম্যানুয়াল
app.use((req, res, next) => {
    res.setHeader('X-Content-Type-Options', 'nosniff');
    res.setHeader('X-Frame-Options', 'DENY');
    res.setHeader('X-XSS-Protection', '1; mode=block');
    res.setHeader('Strict-Transport-Security', 'max-age=31536000');
    next();
});
```

---

## পাসওয়ার্ড সিকিউরিটি

### হ্যাশিং
```javascript
const bcrypt = require('bcrypt');

// হ্যাশ পাসওয়ার্ড
const hash = await bcrypt.hash(password, 10);

// ভ্যালিডেট
const match = await bcrypt.compare(inputPassword, hash);
```

### বেস্ট প্র্যাকটিস
- প্লেইন টেক্সট স্টোর করবেন না
- bcrypt বা Argon2 ব্যবহার করুন
- সল্ট অবশ্যই ব্যবহার করুন
- মিনিমাম পাসওয়ার্ড স্ট্রেংথ

---

## এনভায়রনমেন্ট ভেরিয়েবল

```bash
# .env ফাইল (গিটে কমিট করবেন না)
DATABASE_URL=postgresql://user:pass@localhost/db
API_KEY=secret_key_here
JWT_SECRET=jwt_secret_here

# .gitignore
.env
.env.local
```

---

## কী শিখবেন

- OWASP Top 10
- SQL ইনজেকশন প্রতিরোধ
- XSS ও CSRF প্রতিরোধ
- সিকিউরিটি হেডার
- পাসওয়ার্ড হ্যাশিং
- এনভায়রনমেন্ট ভেরিয়েবল
