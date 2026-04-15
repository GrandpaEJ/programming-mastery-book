# authentication ও authorization

user authentication ও authorization।

---

## authentication কী?

authentication = user কে তা যাচাই

---

## authorization কী?

authorization = user কি করতে পারবে তা যাচাই

---

## authentication method

### session based
```javascript
// সেশন তৈরি
app.post('/login', (req, res) => {
    const user = authenticate(req.body);
    req.session.userId = user.id;
    res.send('Logged in');
});
```
- server side storage
- scaling সমস্যা
- সাধারণ অ্যাপে ভালো

### token based (JWT)
```javascript
const jwt = require('jsonwebtoken');

// token generate
const token = jwt.sign(
    { userId: user.id },
    process.env.JWT_SECRET,
    { expiresIn: '1h' }
);

// token validate
const decoded = jwt.verify(token, process.env.JWT_SECRET);
```
- stateless
- scalable
- মোবাইল অ্যাপে ভালো

---

## JWT (JSON Web Token)

### structure
```
Header.Payload.Signature
```

### benefit
- stateless
- cross-platform
- self-contained

### limitation
- revoke করা কঠিন
- token size বড়
- expiry management

---

## OAuth 2.0

### flow
```
User → App → Auth Server → User Approval
    ↓
Token
```

### usage
- সোশ্যাল লগইন (Google, GitHub)
- third party access
- API authentication

---

## authorization model

### RBAC (Role-Based Access Control)
```javascript
const roles = {
    admin: ['read', 'write', 'delete'],
    user: ['read', 'write'],
    guest: ['read']
};

function checkPermission(role, action) {
    return roles[role].includes(action);
}
```

### ABAC (Attribute-Based Access Control)
```javascript
function checkPermission(user, resource, action) {
    // ইউজার অ্যাট্রিবিউট, রিসোর্স অ্যাট্রিবিউট
    // কন্টেক্সট বিবেচনা করে ডিসিশন
    return user.role === 'admin' && resource.owner === user.id;
}
```

---

## বেস্ট প্র্যাকটিস

- **HTTPS** - সব অথেন্টিকেশন HTTPS-এ
- **token expiry** - ছোট TTL
- **refresh token** - long-live token
- **multi-factor** - 2FA ব্যবহার করুন
- **rate limiting** - brute force প্রতিরোধ

---

## কী শিখবেন

- authentication বনাম authorization
- session based authentication
- JWT ও OAuth 2.0
- RBAC ও ABAC
- সিকিউরিটি বেস্ট প্র্যাকটিস
