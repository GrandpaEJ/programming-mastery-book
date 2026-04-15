# CI/CD pipeline

CI/CD হল automated build, test ও deployment।

---

## CI/CD কী?

**CI (Continuous Integration)** - কোড পুশে অটো টেস্ট ও বিল্ড

**CD (Continuous Deployment)** - pass হলে auto deploy

---

## CI/CD pipeline stage

```
Code Push
    ↓
Build
    ↓
Test (Unit, Integration)
    ↓
Package
    ↓
Deploy (Staging)
    ↓
Test (E2E)
    ↓
Deploy (Production)
```

---

## basic pipeline

```yaml
pipeline:
  stages:
    - build
    - test
    - deploy

build:
  stage: build
  script:
    - npm install
    - npm run build

test:
  stage: test
  script:
    - npm test
  needs: [build]

deploy:
  stage: deploy
  script:
    - npm run deploy
  needs: [test]
  only:
    - main
```

---

## এনভায়রনমেন্ট

### ডেভেলপমেন্ট
- প্রতি commit-এ deploy
- দ্রুত ফিডব্যাক
- ডিবাগিং সহজ

### স্টেজিং
- main branch-এ deploy
- QA টেস্টিং
- প্রোডাকশন আগে চেক

### প্রোডাকশন
- release-এ deploy
- blue-green deployment
- রোলব্যাক সাপোর্ট

---

## স্ট্র্যাটেজি

### blue-green deployment
```
Blue (Current) → Green (New)
    ↓
Switch Traffic
    ↓
Blue (Old) ← Green (Current)
```

### canary deployment
```
সব ইউজার → পুরনো ভার্সন
10% ইউজার → নতুন ভার্সন
50% ইউজার → নতুন ভার্সন
100% ইউজার → নতুন ভার্সন
```

---

## monitoring ও alert

### মেট্রিক্স
- build success rate
- deploy frequency
- failed pipeline
- deploy time

### অ্যালার্ট
- build fail
- deploy fail
- performance degrade

---

## কী শিখবেন

- CI/CD concept
- pipeline design
- environment management
- deployment strategy
- monitoring ও alerting
