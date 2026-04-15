# GitHub Actions

GitHub Actions হল GitHub-এর নেটিভ CI/CD টুল।

---

## কেন GitHub Actions?

- **ফ্রি** - পাবলিক রিপোজিটরিতে আনলিমিটেড
- **ইন্টিগ্রেটেড** - GitHub-এর সাথে সরাসরি
- **YAML কনফিগ** - সহজ সেটআপ
- **মার্কেটপ্লেস** - প্রি-বিল্ট অ্যাকশন
- **মাল্টি-প্ল্যাটফর্ম** - Linux, macOS, Windows

---

## বেসিক ওয়ার্কফ্লো

```yaml
name: CI

on:
  push:
    branches: [ main ]
  pull_request:
    branches: [ main ]

jobs:
  build:
    runs-on: ubuntu-latest

    steps:
    - name: Checkout code
      uses: actions/checkout@v3

    - name: Setup Node.js
      uses: actions/setup-node@v3
      with:
        node-version: '18'

    - name: Install dependencies
      run: npm ci

    - name: Run tests
      run: npm test

    - name: Build
      run: npm run build
```

---

## মাল্টি-জব

```yaml
name: CI/CD

on: [push]

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      - name: Run tests
        run: npm test

  build:
    needs: test
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      - name: Build
        run: npm run build

  deploy:
    needs: build
    runs-on: ubuntu-latest
    steps:
      - name: Deploy
        run: echo "Deploying..."
```

---

## মাল্টি-প্ল্যাটফর্ম

```yaml
jobs:
  test:
    strategy:
      matrix:
        os: [ubuntu-latest, macos-latest, windows-latest]
        node-version: [16, 18, 20]
    runs-on: ${{ matrix.os }}
    steps:
      - uses: actions/checkout@v3
      - uses: actions/setup-node@v3
        with:
          node-version: ${{ matrix.node-version }}
      - run: npm test
```

---

## ডকার বিল্ড ও পুশ

```yaml
name: Docker

on: [push]

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      
      - name: Login to Docker Hub
        uses: docker/login-action@v2
        with:
          username: ${{ secrets.DOCKER_USERNAME }}
          password: ${{ secrets.DOCKER_PASSWORD }}
      
      - name: Build and push
        uses: docker/build-push-action@v4
        with:
          context: .
          push: true
          tags: username/app:latest
```

---

## এনভায়রনমেন্ট ভেরিয়েবল

```yaml
env:
  NODE_ENV: production
  DATABASE_URL: ${{ secrets.DATABASE_URL }}

steps:
  - name: Build
    env:
      API_KEY: ${{ secrets.API_KEY }}
    run: npm run build
```

---

## ক্যাশিং

```yaml
steps:
  - name: Cache node modules
    uses: actions/cache@v3
    with:
      path: ~/.npm
      key: ${{ runner.os }}-node-${{ hashFiles('**/package-lock.json') }}
```

---

## আর্টিফ্যাক্ট

```yaml
steps:
  - name: Build
    run: npm run build
  
  - name: Upload artifact
    uses: actions/upload-artifact@v3
    with:
      name: build
      path: dist/
```

---

## কী শিখবেন

- YAML ওয়ার্কফ্লো সিনট্যাক্স
- মাল্টি-জব ও ডিপেনডেন্সি
- মাল্টি-প্ল্যাটফর্ম টেস্টিং
- ডকার ইন্টিগ্রেশন
- সিক্রেটস ম্যানেজমেন্ট
