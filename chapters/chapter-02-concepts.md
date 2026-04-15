# Chapter 2: Mastering the Concepts (The "What")

এখানে আপনি চারটি ল্যাঙ্গুয়েজের কমন টার্মগুলো শিখবেন।

---

## 2.1 Data Transformation (JSON & Structs)

### Why Data Transformation Matters

সার্ভার শুধু টেক্সট বোঝে। আপনার কোডের অবজেক্টকে টেক্সটে রূপান্তর করতে হয়।

**When:**
- Sending data to frontend
- Saving to database
- API communication
- Configuration files

### Dynamic vs Static Typing

**Dynamic (JavaScript/Python):**
```javascript
// JavaScript - No type definition needed
const user = {
    id: 1,
    name: "John",
    email: "john@example.com"
};

const jsonString = JSON.stringify(user);
const parsedUser = JSON.parse(jsonString);
```

```python
# Python - Dictionary is dynamic
import json

user = {
    "id": 1,
    "name": "John",
    "email": "john@example.com"
}

json_string = json.dumps(user)
parsed_user = json.loads(json_string)
```

**Static (Go/Rust):**
```go
// Go - Must define struct
type User struct {
    ID    int    `json:"id"`
    Name  string `json:"name"`
    Email string `json:"email"`
}

user := User{ID: 1, Name: "John", Email: "john@example.com"}
jsonBytes, _ := json.Marshal(user)
```

```rust
// Rust - Must define struct with derives
use serde::{Serialize, Deserialize};

#[derive(Serialize, Deserialize)]
struct User {
    id: i32,
    name: String,
    email: String,
}

let user = User { id: 1, name: "John".to_string(), email: "john@example.com".to_string() };
let json_string = serde_json::to_string(&user).unwrap();
```

### Benefit of Static Types

**"Undefined" values are caught at compile time**, not runtime.

---

## 2.2 The Request Lifecycle & Context (ctx)

### Why Context Matters

একটি রিকোয়েস্ট কতক্ষণ বাঁচবে এবং তার সাথে কী কী তথ্য (User ID, Trace ID) থাকবে তা কন্ট্রোল করার জন্য।

**When:**
- Creating middleware
- Handling request cancellation
- Passing request-scoped values
- Timeout management

### Go's Context Package

```go
package main

import (
    "context"
    "fmt"
    "time"
)

func main() {
    // Create context with timeout
    ctx, cancel := context.WithTimeout(context.Background(), 5*time.Second)
    defer cancel()
    
    // Add values to context
    ctx = context.WithValue(ctx, "userID", 123)
    ctx = context.WithValue(ctx, "traceID", "abc-xyz")
    
    // Pass to functions
    processRequest(ctx)
}

func processRequest(ctx context.Context) {
    userID := ctx.Value("userID")
    traceID := ctx.Value("traceID")
    
    // Check for cancellation
    select {
    case <-ctx.Done():
        fmt.Println("Request cancelled or timed out")
        return
    default:
        // Process request
    }
}
```

### Equivalent Concepts in Other Languages

| Language | Context Mechanism |
|----------|------------------|
| **JavaScript (Express)** | `req` object, `res.locals` |
| **Python (FastAPI)** | `Request` object, dependency injection |
| **Rust (Actix)** | `HttpRequest` extensions |

### Why Understanding Context Helps

Go-তে `context` প্যাকেজটি গভীরভাবে পড়ুন। এটি বুঝলে অন্য সব ল্যাঙ্গুয়েজের `request object` আপনার কাছে সহজ মনে হবে।

---

## 2.3 Error Handling Strategies

### Why Error Handling is Critical

backend-এ error মানেই server crash।

**When:**
- Database queries
- File reads
- API calls
- Any I/O operation

### Strategy 1: Try-Catch (JavaScript/Python)

```javascript
// JavaScript
try {
    const result = await database.query("SELECT * FROM users");
    return result;
} catch (error) {
    console.error("Database error:", error);
    throw new Error("Failed to fetch users");
}
```

```python
# Python
try:
    result = database.query("SELECT * FROM users")
    return result
except DatabaseError as e:
    print(f"Database error: {e}")
    raise Exception("Failed to fetch users")
```

**Pros:**
- Familiar to most developers
- Can catch multiple error types
- Can have finally blocks for cleanup

**Cons:**
- Runtime only - compiler doesn't help
- Easy to forget to handle
- Hidden control flow

### Strategy 2: Error as Value (Go)

```go
// Go - Error is a return value
func getUser(id int) (*User, error) {
    user, err := database.QueryUser(id)
    if err != nil {
        return nil, fmt.Errorf("failed to fetch user: %w", err)
    }
    return user, nil
}

// Caller must handle error
user, err := getUser(123)
if err != nil {
    log.Printf("Error: %v", err)
    return
}
```

**Pros:**
- Compiler forces you to handle errors
- Explicit control flow
- No hidden exceptions

**Cons:**
- Verbose
- Can be ignored with `_`

### Strategy 3: Option and Result Types (Rust)

```rust
// Rust - The safest error handling
use std::fs::File;
use std::io::{self, Read};

fn read_file(path: &str) -> Result<String, io::Error> {
    let mut file = File::open(path)?;  // ? propagates error
    let mut contents = String::new();
    file.read_to_string(&mut contents)?;
    Ok(contents)
}

// Option for nullable values
fn find_user(id: i32) -> Option<User> {
    if id > 0 {
        Some(User { id, name: "John".to_string() })
    } else {
        None
    }
}

// Usage
match read_file("config.txt") {
    Ok(contents) => println!("File contents: {}", contents),
    Err(e) => println!("Error reading file: {}", e),
}

// Or use unwrap (panics on error) - NOT recommended for production
let contents = read_file("config.txt").unwrap();
```

**Pros:**
- Compile-time safety
- No null pointer exceptions
- Must handle all cases
- Type system enforces error handling

**Cons:**
- Steep learning curve
- Can be verbose without `?` operator

### Comparison Table

| Feature | Try-Catch (JS/Py) | Error as Value (Go) | Option/Result (Rust) |
|---------|-------------------|---------------------|----------------------|
| Compile-time safety | No | Partial | Yes |
| Force handling | No | Yes | Yes |
| Null safety | No | No | Yes |
| Verbosity | Low | High | Medium |
| Learning curve | Low | Low | High |

---

## Chapter Summary

- **Data Transformation:** Static types prevent "undefined" errors
- **Context:** Controls request lifecycle and scoped values
- **Error Handling:** Rust's `Option`/`Result` is the safest system

**Key Takeaway:** Understanding these concepts across all four languages gives you a complete toolkit for any backend project.
