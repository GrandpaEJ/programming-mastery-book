# ইন্টিগ্রেশন টেস্টিং

ইন্টিগ্রেশন টেস্টিং হল একাধিক কম্পোনেন্ট একসাথে টেস্ট করা।

---

## কেন ইন্টিগ্রেশন টেস্টিং?

- **কম্পোনেন্ট ইন্টারঅ্যাকশন** - একসাথে কাজ করে কিনা
- **API টেস্টিং** - এন্ডপয়েন্ট কাজ করে কিনা
- **ডাটাবেস টেস্টিং** - কোয়েরি সঠিক কিনা
- **এন্ড-টু-এন্ড** - ফুল ফ্লো টেস্ট

---

## ইউনিট vs ইন্টিগ্রেশন

| ফিচার | ইউনিট | ইন্টিগ্রেশন |
|--------|-------|-------------|
| **স্কোপ** | এক ফাংশন | একাধিক কম্পোনেন্ট |
| **স্পিড** | খুব ফাস্ট | ধীর |
| **কস্ট** | সস্তা | দামী |
| **মক** | প্রচুর ব্যবহার | কম ব্যবহার |

---

## API টেস্টিং

### JavaScript (Supertest)

```javascript
const request = require('supertest');
const app = require('./app');

describe('User API', () => {
    test('GET /users returns users', async () => {
        const response = await request(app)
            .get('/users')
            .expect(200);
        
        expect(response.body).toBeInstanceOf(Array);
    });

    test('POST /users creates user', async () => {
        const response = await request(app)
            .post('/users')
            .send({ name: 'John', email: 'john@example.com' })
            .expect(201);
        
        expect(response.body.name).toBe('John');
    });
});
```

### Python (pytest)

```python
def test_get_users(client):
    response = client.get('/users')
    assert response.status_code == 200
    assert isinstance(response.json(), list)

def test_create_user(client):
    response = client.post('/users', json={
        'name': 'John',
        'email': 'john@example.com'
    })
    assert response.status_code == 201
    assert response.json()['name'] == 'John'
```

---

## ডাটাবেস টেস্টিং

### Test Database সেটআপ

```javascript
// টেস্ট ডাটাবেস ব্যবহার
beforeAll(async () => {
    await connectToTestDatabase();
});

afterAll(async () => {
    await cleanupTestDatabase();
});

beforeEach(async () => {
    await resetTestDatabase();
});
```

---

## এন্ড-টু-এন্ড টেস্টিং

### Playwright (JavaScript)

```javascript
const { test, expect } = require('@playwright/test');

test('user can login', async ({ page }) => {
    await page.goto('https://example.com/login');
    await page.fill('input[name="email"]', 'test@example.com');
    await page.fill('input[name="password"]', 'password');
    await page.click('button[type="submit"]');
    
    await expect(page).toHaveURL(/dashboard/);
});
```

---

## টেস্ট পিরামিড

```
E2E Tests (10%)
    ↓
Integration Tests (30%)
    ↓
Unit Tests (60%)
```

**কারণ:**
- ইউনিট টেস্ট: সস্তা, ফাস্ট, অনেক
- ইন্টিগ্রেশন টেস্ট: মাঝারি, মডারেট
- E2E টেস্ট: দামী, স্লো, কম

---

## কী শিখবেন

- API টেস্টিং
- ডাটাবেস টেস্টিং
- E2E টেস্টিং
- টেস্ট এনভায়রনমেন্ট সেটআপ
- টেস্ট পিরামিড ব্যবহার
