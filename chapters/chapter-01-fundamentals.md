# Chapter 1: The Core Fundamentals (The "Why")

কোনো ল্যাঙ্গুয়েজে হাত দেওয়ার আগে আপনাকে কম্পিউটার সায়েন্সের কিছু বেসিক বুঝতে হবে।

---

## 1.1 Memory Management

### Stack (স্ট্যাক) vs Heap (হিপ)

**Stack:**
- Static memory allocation
- Last In, First Out (LIFO) structure
- Fast allocation and deallocation
- Fixed size at compile time
- Stores local variables, function parameters

**Heap:**
- Dynamic memory allocation
- Manual or garbage collected
- Slower allocation
- Variable size at runtime
- Stores objects, data structures

### Language Differences

| Language | Memory Model | Management |
|----------|-------------|------------|
| **JavaScript** | Automatic | Garbage Collector |
| **Python** | Automatic | Garbage Collector + Reference Counting |
| **Go** | Automatic | Garbage Collector |
| **Rust** | Manual (Compile-time) | Ownership System |

**Why Rust requires you to think about memory:**
Rust has no garbage collector. Instead, it uses an **ownership system** where the compiler tracks who owns what memory at compile time. This prevents:
- Memory leaks
- Dangling pointers
- Double-free errors

---

## 1.2 Compilation vs Interpretation

### Compiled Languages (Go, Rust)

**Process:**
```
Source Code → Compiler → Machine Code → Execution
```

**Advantages:**
- Faster execution
- Type checking at compile time
- Optimized machine code
- No runtime interpreter needed

### Interpreted Languages (JavaScript, Python)

**Process:**
```
Source Code → Interpreter → Execution (line by line)
```

**Advantages:**
- Faster development cycle
- Dynamic typing
- Easier debugging
- Platform independence

### Why Compiled Languages Are Faster

1. **Ahead-of-time optimization** - Compiler analyzes entire codebase
2. **Direct machine code** - No interpreter overhead
3. **Static type checking** - Type decisions made at compile time
4. **Memory layout optimization** - Better cache locality

---

## 1.3 Data Structures

### Essential Data Structures for Backend

#### 1. Array
- **When to use:** Fast index-based access
- **Time Complexity:** O(1) access, O(n) search
- **All languages:** Native support

#### 2. Linked List
- **When to use:** Frequent insertions/deletions
- **Time Complexity:** O(1) insertion, O(n) access
- **Variants:** Singly, Doubly, Circular

#### 3. HashMap (The "Map")
- **When to use:** Key-value lookups
- **Time Complexity:** O(1) average case
- **Example implementations:**
  - JavaScript: `Map`, `Object`
  - Python: `dict`
  - Go: `map`
  - Rust: `HashMap`

```javascript
// JavaScript
const userMap = new Map();
userMap.set("id", 1);
userMap.set("name", "John");
```

```python
# Python
user_map = {"id": 1, "name": "John"}
```

```go
// Go
userMap := map[string]interface{}{
    "id":   1,
    "name": "John",
}
```

```rust
// Rust
use std::collections::HashMap;

let mut user_map = HashMap::new();
user_map.insert("id", 1);
user_map.insert("name", "John");
```

#### 4. Binary Tree
- **When to use:** Hierarchical data, sorted data
- **Variants:** Binary Search Tree, AVL Tree, Red-Black Tree
- **Time Complexity:** O(log n) for balanced trees

---

## Chapter Summary

- **Memory:** Stack for static, Heap for dynamic
- **Compilation:** AOT optimization makes code faster
- **Data Structures:** Choose based on access patterns

**Key Takeaway:** Understanding these fundamentals makes learning any new language easier because you'll recognize the underlying patterns.
