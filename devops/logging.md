# logging

application logging ও debugging।

---

## কেন logging?

- **ডিবাগিং** - ইস্যু ট্র্যাক করা
- **অডিট** - কি হয়েছে তা জানা
- **অ্যানালিটিক্স** - ইউজার বিহেভিয়ার বোঝা
- **সিকিউরিটি** - সন্দেহজনক অ্যাক্টিভিটি ট্র্যাক

---

## log level

| লেভেল | ব্যবহার |
|--------|-------|
| **ERROR** | এরর যা অ্যাপ ব্রেক করে |
| **WARN** | সমস্যা যা এখন ক্রিটিক্যাল নয় |
| **INFO** - সাধারণ তথ্য |
| **DEBUG** - ডিটেইলড ডিবাগিং ইনফো |

---

## log structure

```javascript
// structured log
const log = {
    timestamp: '2024-01-01T10:00:00Z',
    level: 'info',
    message: 'User logged in',
    context: {
        userId: 123,
        ip: '192.168.1.1',
        userAgent: 'Mozilla/5.0...'
    }
};

console.log(JSON.stringify(log));
```

---

## logging best practice

### কী লগ করবেন
- রিকোয়েস্ট শুরু ও শেষ
- এরর ও এক্সসেপশন
- গুরুত্বপূর্ণ বিজনেস ইভেন্ট
- সিকিউরিটি ইভেন্ট

### কী লগ করবেন না
- পাসওয়ার্ড
- সংবেদনশীল ডাটা
- বড় ডাটাবেস রেজাল্ট
- অপ্রয়োজনীয় ডিবাগ ইনফো

---

## log aggregation

### ELK Stack
- **Elasticsearch** - সার্চ ও স্টোর
- **Logstash** - log processing
- **Kibana** - ভিজুয়ালাইজেশন

### সিম্পল বিকল্প
- **CloudWatch** (AWS)
- **Datadog**
- **Sentry** (এরর ট্র্যাকিং)

---

## log rotation

```javascript
const winston = require('winston');

const logger = winston.createLogger({
    level: 'info',
    format: winston.format.json(),
    transports: [
        new winston.transports.File({ 
            filename: 'error.log', 
            level: 'error' 
        }),
        new winston.transports.File({ 
            filename: 'combined.log' 
        })
    ]
});

// rotation (file size অনুযায়ী)
new winston.transports.File({
    filename: 'app.log',
    maxsize: 5242880, // 5MB
    maxFiles: 5
});
```

---

## কী শিখবেন

- log level ও ব্যবহার
- structured logging
- log aggregation tool
- log rotation ও retention
- secure logging practice
