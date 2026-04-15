# Chapter 6: Summary Roadmap

## 6-Month Learning Timeline

| সময়কাল | focus | language practice |
| :--- | :--- | :--- |
| **Week 1-2** | computer science basic | memory, stack/heap concept |
| **Week 3-6** | language syntax ও type system | Go (strictness) ও JS (flexibility) তুলনা করুন |
| **Week 7-10** | API ও database design | এই ৪টি language-এই একটি করে CRUD API বানান |
| **Week 11-14** | concurrency ও distributed system | Go-তে goroutine ও Rust-এ thread নিয়ে কাজ করুন |
| **Ongoing** | deployment ও Docker | আপনার code-কে containerize করা শিখুন |

---

## Detailed Weekly Breakdown

### Phase 1: Core Fundamentals (Weeks 1-2)

**Topics:**
- Memory management (Stack vs Heap)
- Compilation vs Interpretation
- Data Structures (Array, Linked List, HashMap, Binary Tree)

**Activities:**
- Read about how memory works in different languages
- Implement a HashMap from scratch in one language
- Compare memory allocation in Go vs Rust

**Deliverable:**
- A blog post or notes explaining memory concepts

---

### Phase 2: Language Syntax & Type Systems (Weeks 3-6)

**Approach:**
**Go (Strict)** → **JavaScript (Flexible)**

**Week 3-4: Go**
- Variables, types, structs
- Functions, methods, interfaces
- Packages and modules
- Error handling patterns

**Week 5-6: JavaScript**
- Dynamic typing vs static typing
- Prototypes vs classes
- Async/await and promises
- Module systems (CommonJS, ES6)

**Exercise:**
- Build the same CLI tool in both languages
- Compare the experience

---

### Phase 3: API & Database Design (Weeks 7-10)

**Goal:** একটি করে CRUD API বানান এই ৪টি language-এই

**API Requirements:**
- User registration/login
- CRUD operations for a resource (e.g., Posts, Products)
- Database integration
- Basic authentication

| Week | Language | Framework |
|------|----------|-----------|
| 7 | JavaScript | Express.js |
| 8 | Python | FastAPI |
| 9 | Go | Gin or stdlib |
| 10 | Rust | Actix-web |

**Database:** PostgreSQL (use same schema for all)

---

### Phase 4: Concurrency & Distributed Systems (Weeks 11-14)

**Focus:**
- Go-তে goroutine ও Rust-এ thread নিয়ে কাজ করুন

**Week 11-12: Go**
- Goroutines and channels
- Select statement
- Context package
- Build a worker pool
- Implement a rate limiter

**Week 13-14: Rust**
- Threads and message passing
- Shared state with Mutex
- Async/await with Tokio
- Build the same worker pool
- Compare with Go implementation

**Project:**
- A concurrent web scraper
- Real-time chat server

---

### Phase 5: Deployment & DevOps (Ongoing)

**Topics:**
- আপনার code-কে containerize করা শিখুন (Docker)
- Docker basics
- Docker Compose
- CI/CD pipelines
- Cloud deployment (AWS/GCP/Azure)

**Deliverables:**
- Dockerize all your APIs
- Set up a CI/CD pipeline
- Deploy one project to the cloud

---

## Language-Specific Learning Paths

### If You Start with Go (Recommended for Structure)

**Why Go first:**
- Forces good habits (error handling, formatting)
- Easy to learn, hard to master
- Great standard library
- Compile-time safety without complexity

**Path:**
1. Go basics (2 weeks)
2. Go web development (2 weeks)
3. Go concurrency (2 weeks)
4. Then learn Rust (will feel familiar)
5. Then JavaScript/Python (will feel easy)

### If You Start with JavaScript (Recommended for Quick Wins)

**Why JavaScript first:**
- Immediate visual feedback
- Huge ecosystem
- Easiest to get started
- Full-stack with one language

**Path:**
1. JavaScript basics (2 weeks)
2. Node.js and Express (2 weeks)
3. Then Go (learn strict typing)
4. Then Rust (learn memory safety)
5. Python (for data/scripts)

---

## Recommended Resources

### Books
- "The Go Programming Language" - Donovan & Kernighan
- "The Rust Programming Language" (free online)
- "You Don't Know JS" - Kyle Simpson
- "Fluent Python" - Luciano Ramalho

### Online Resources
- **Go:** go.dev/tour, Go by Example
- **Rust:** rustlings, The Book
- **JavaScript:** MDN, JavaScript.info
- **Python:** official docs, Real Python

### Practice Platforms
- LeetCode (algorithms)
- Exercism (language tracks)
- Build your own projects

---

## Success Metrics

By the end of this roadmap, you should be able to:

- [ ] Explain memory management differences between all 4 languages
- [ ] Build a REST API in any of the 4 languages
- [ ] Implement concurrent code in Go and Rust
- [ ] Design a database schema and use it with ORMs
- [ ] Containerize and deploy an application
- [ ] Switch between languages without mental friction

---

## Final Thoughts

### Why This Roadmap?

১. **Go** আপনাকে শেখাবে **Efficiency**।  
২. **Rust** আপনাকে শেখাবে **Safety** ও **Low-level control**।  
৩. **JS/Python** আপনাকে শেখাবে **Speed of development**।

আপনি যদি শুরুতে **Go** দিয়ে শুরু করেন, তবে আপনার টাইপ সিস্টেম এবং কনকারেন্সি নিয়ে ভয় কেটে যাবে। এরপর Rust শিখলে আপনি মেমোরি নিয়ে মাস্টার হয়ে যাবেন। তখন JS বা Python আপনার কাছে স্রেফ খেলনা মনে হবে।

### Your Decision

**Strict (যেমন Go)** নাকি **Flexible (যেমন JS)** ল্যাঙ্গুয়েজ দিয়ে হাতেখড়ি করা আপনার স্টাইলের সাথে মিলবে?

- **Choose Go if:** You want structure, compile-time safety, and plan to work on backend systems
- **Choose JavaScript if:** You want quick results, visual feedback, and full-stack development

Both paths lead to the same destination: **Architectural Programming Mastery**.

---

*Good luck on your journey! Remember: it's not about the syntax, it's about understanding how systems work.*
