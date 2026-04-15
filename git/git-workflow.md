# Git ওয়ার্কফ্লো

টিমে কাজ করার জন্য স্ট্যান্ডার্ড Git ওয়ার্কফ্লো।

---

## Git Flow

### মেইন branch

| branch | কাজ |
|--------|-----|
| **main/master** | প্রোডাকশন code |
| **develop** | ডেভেলপমেন্ট code |
| **feature/*** | নতুন feature |
| **bugfix/*** | bug fix |
| **release/*** | রিলিজ প্রস্তুতি |
| **hotfix/*** | প্রোডাকশন bug fix |

---

## feature branch workflow

```
1. develop থেকে feature branch তৈরি
   git checkout develop
   git checkout -b feature/login

2. code লিখুন ও commit করুন
   git add .
   git commit -m "Add login page"

3. develop-এ merge
   git checkout develop
   git merge feature/login

4. feature branch delete
   git branch -d feature/login
```

---

## Pull Request (PR)

### PR তৈরি

1. feature branch push করুন
   ```bash
   git push -u origin feature/login
   ```

2. GitHub-এ PR তৈরি করুন
   - টাইটেল দিন
   - বর্ণনা লিখুন
   - রিভিউয়ার ট্যাগ করুন

3. রিভিউ ও merge

---

## commit message convention

```
feat: add user authentication
fix: resolve login bug
docs: update README
style: format code
refactor: simplify function
test: add unit tests
chore: update dependencies
```

**format:**
```
type(scope): subject

body (optional)

footer (optional)
```

---

## Code Review বেস্ট প্র্যাকটিস

- **ছোট PR** - বড় পরিবর্তন ভাগ করুন
- **স্পষ্ট বর্ণনা** - কি পরিবর্তন করলেন
- **টেস্ট** - টেস্ট যোগ করুন
- **consistency** - স্টাইল maintain করুন
- **feedback** - ইতিবাচক ও constructive

---

## কী শিখবেন

- Git Flow branching
- feature branch workflow
- Pull Request process
- commit message convention
- Code Review best practice
