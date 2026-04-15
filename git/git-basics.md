# Git বেসিকস

Git হল ভার্সন কন্ট্রোল সিস্টেম যা কোড ট্র্যাক করতে ব্যবহৃত হয়।

---

## কেন Git?

- **ভার্সন ট্র্যাকিং** - প্রতিটি পরিবর্তনের ইতিহাস
- **কোলাবরেশন** - টিমে একসাথে কাজ
- **ব্যাকআপ** - কোড লস রোধে
- **রোলব্যাক** - পুরনো ভার্সনে ফিরে যাওয়া
- **branching** - প্যারালেল development

---

## বেসিক কমান্ড

```bash
# রিপোজিটরি তৈরি
git init
git clone https://github.com/user/repo.git

# স্ট্যাটাস দেখা
git status

# ফাইল স্টেজ করা
git add file.txt
git add .                    # সব ফাইল
git add *.js                 # প্যাটার্ন

# কমিট করা
git commit -m "Initial commit"
git commit -am "Quick commit"  # স্টেজড ও আনস্টেজড

# লগ দেখা
git log
git log --oneline
git log --graph
```

---

## branching

```bash
# branch তৈরি
git branch feature/login
git checkout -b feature/login  # তৈরি ও switch

# branch switch
git checkout main
git switch main

# branch list
git branch
git branch -r                 # remote

# branch delete
git branch -d feature/login
```

---

## merging

```bash
# merge branch
git checkout main
git merge feature/login

# rebase (cleaner history)
git checkout feature/login
git rebase main

# conflict resolve
# ফাইল ম্যানুয়ালি এডিট করুন
git add resolved-file.txt
git rebase --continue
```

---

## remote

```bash
# remote যোগ
git remote add origin https://github.com/user/repo.git

# push
git push origin main
git push -u origin feature/login

# pull
git pull origin main
git fetch origin               # download, merge না

# remote list
git remote -v
```

---

## undo ও reset

```bash
# unstage file
git restore file.txt

# staged file unstage
git restore --staged file.txt

# commit undo (commit রাখে, পরিবর্তন রাখে)
git reset HEAD~1

# hard reset (সব পরিবর্তন delete)
git reset --hard HEAD~1

# commit revert (নতুন commit)
git revert HEAD
```

---

## stash

```bash
# পরিবর্তন stash
git stash
git stash save "message"

# stash list
git stash list

# stash প্রয়োগ
git stash pop
git stash apply

# stash delete
git stash drop
```

---

## .gitignore

```gitignore
# Node_modules
node_modules/
package-lock.json

# Environment
.env
.env.local

# Build
dist/
build/

# IDE
.vscode/
.idea/

# Logs
*.log
```

---

## কী শিখবেন

- বেসিক কমান্ড
- branching ও merging
- remote operation
- conflict resolution
- ইউনডু ও রিসেট
