# monitoring

application monitoring ও alerting।

---

## কেন মনিটরিং?

- **ইস্যু আগে ধরা** - ইউজার আগে জানুন
- **পারফরম্যান্স ট্র্যাক** - bottleneck চিহ্নিত করুন
- **ক্যাপাসিটি প্ল্যানিং** - স্কেলিং সময় জানুন
- **SLA মেইনটেন** - আপটাইম গ্যারান্টি

---

## মেট্রিক্স টাইপ

### গোল্ডেন সিগনালস
- **Latency** - রেসপন্স টাইম
- **Traffic** - রিকোয়েস্ট কাউন্ট
- **Errors** - এরর রেট
- **Saturation** - রিসোর্স ইউসেজ

---

## মনিটরিং টুল

### Prometheus
- টাইম সিরিজ ডাটাবেস
- মাল্টিমেট্রিক কালেকশন
- প্রমিথিয়াস কোয়েরি ভাষা

### Grafana
- ভিজুয়ালাইজেশন ড্যাশবোর্ড
- প্রমিথিয়াস ইন্টিগ্রেশন
- অ্যালার্ট ও নোটিফিকেশন

---

## মেট্রিক্স কালেকশন

```javascript
// Prometheus ক্লায়েন্ট
const client = require('prom-client');

const httpRequestDuration = new client.Histogram({
    name: 'http_request_duration_seconds',
    help: 'Duration of HTTP requests in seconds',
    labelNames: ['method', 'route', 'status_code']
});

app.use((req, res, next) => {
    const start = Date.now();
    res.on('finish', () => {
        const duration = (Date.now() - start) / 1000;
        httpRequestDuration
            .labels(req.method, req.route, res.statusCode)
            .observe(duration);
    });
    next();
});
```

---

## অ্যালার্টিং

### অ্যালার্ট রুল
```yaml
# Prometheus Alert
- alert: HighErrorRate
  expr: rate(http_requests_total{status=~"5.."}[5m]) > 0.1
  for: 5m
  annotations:
    summary: "High error rate detected"
```

### অ্যালার্ট চ্যানেল
- Email
- Slack
- PagerDuty
- SMS

---

## হেলথ চেক

```javascript
app.get('/health', (req, res) => {
    const health = {
        status: 'healthy',
        uptime: process.uptime(),
        memory: process.memoryUsage(),
        database: await checkDatabase()
    };
    
    if (health.database.status !== 'healthy') {
        health.status = 'unhealthy';
        return res.status(503).json(health);
    }
    
    res.json(health);
});
```

---

## কী শিখবেন

- মেট্রিক্স টাইপ ও কালেকশন
- Prometheus ও Grafana ব্যবহার
- অ্যালার্টিং সেটআপ
- হেলথ চেক ইমপ্লিমেন্ট
- ড্যাশবোর্ড ডিজাইন
