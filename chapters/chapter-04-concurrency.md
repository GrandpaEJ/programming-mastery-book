# Chapter 4: Concurrency & Parallelism (The "Pro" Level)

এটিই একজন সাধারণ ডেভেলপার এবং একজন সিনিয়র ডেভেলপারের মধ্যে পার্থক্য তৈরি করে।

---

## 4.1 JavaScript: Event Loop & Promises

### How JavaScript Handles Concurrency

**The Event Loop:**
JavaScript is single-threaded but can handle thousands of requests through:
1. **Call Stack** - Executes synchronous code
2. **Web APIs** - Handle async operations (setTimeout, fetch, etc.)
3. **Callback Queue** - Stores callbacks waiting to execute
4. **Event Loop** - Moves callbacks from queue to stack when stack is empty

### Promises and Async/Await

```javascript
// Promise-based
function fetchUser(id) {
    return new Promise((resolve, reject) => {
        setTimeout(() => {
            if (id > 0) {
                resolve({ id, name: 'John' });
            } else {
                reject(new Error('Invalid ID'));
            }
        }, 100);
    });
}

// Async/Await (syntactic sugar over Promises)
async function getUserData(id) {
    try {
        const user = await fetchUser(id);
        const posts = await fetchPosts(user.id);
        return { user, posts };
    } catch (error) {
        console.error('Error:', error);
        throw error;
    }
}

// Parallel execution with Promise.all
async function getMultipleUsers(ids) {
    const promises = ids.map(id => fetchUser(id));
    const users = await Promise.all(promises);
    return users;
}
```

### Why Single-Threaded JavaScript is Fast

কিভাবে single thread-এ JS হাজার হাজার request সামলায়?

1. **Non-blocking I/O** - Operations don't wait
2. **Event-driven** - Only processes when needed
3. **Callbacks** - Delegate work and continue
4. **V8 optimization** - JIT compilation

---

## 4.2 Go: Goroutines & Channels

### Goroutines

thread-এর চেয়ে হালকা mechanism।

- **Goroutine:** Lightweight thread managed by Go runtime
- **Cost:** ~2KB stack (vs ~1MB for OS thread)
- **Creation:** Just add `go` before a function call

```go
package main

import (
    "fmt"
    "time"
)

func sayHello() {
    for i := 0; i < 5; i++ {
        fmt.Println("Hello", i)
        time.Sleep(100 * time.Millisecond)
    }
}

func sayWorld() {
    for i := 0; i < 5; i++ {
        fmt.Println("World", i)
        time.Sleep(100 * time.Millisecond)
    }
}

func main() {
    go sayHello()  // Runs concurrently
    go sayWorld()  // Runs concurrently
    
    time.Sleep(1 * time.Second) // Wait for goroutines
    fmt.Println("Done")
}
```

### Channels

**Communication between goroutines.**

```go
package main

import "fmt"

func producer(ch chan<- int) {
    for i := 0; i < 5; i++ {
        ch <- i  // Send to channel
        fmt.Printf("Produced: %d\n", i)
    }
    close(ch)
}

func consumer(ch <-chan int, done chan<- bool) {
    for value := range ch {
        fmt.Printf("Consumed: %d\n", value)
    }
    done <- true
}

func main() {
    ch := make(chan int)
    done := make(chan bool)
    
    go producer(ch)
    go consumer(ch, done)
    
    <-done  // Wait for consumer to finish
    fmt.Println("All done")
}
```

### Buffered vs Unbuffered Channels

```go
// Unbuffered - Synchronous
ch := make(chan int)
// Sender blocks until receiver receives

// Buffered - Asynchronous
ch := make(chan int, 10)
// Sender blocks only when buffer is full
```

### Select Statement

```go
package main

import (
    "fmt"
    "time"
)

func main() {
    ch1 := make(chan string)
    ch2 := make(chan string)
    
    go func() {
        time.Sleep(1 * time.Second)
        ch1 <- "from ch1"
    }()
    
    go func() {
        time.Sleep(2 * time.Second)
        ch2 <- "from ch2"
    }()
    
    // Wait for whichever is ready first
    select {
    case msg1 := <-ch1:
        fmt.Println(msg1)
    case msg2 := <-ch2:
        fmt.Println(msg2)
    case <-time.After(3 * time.Second):
        fmt.Println("Timeout")
    }
}
```

---

## 4.3 Rust: Fearless Concurrency

### Ownership Enables Safe Concurrency

memory safety বজায় রেখে কীভাবে multi-threading করা যায়?

```rust
use std::thread;
use std::sync::mpsc;  // Multi-producer, single-consumer
use std::sync::{Arc, Mutex};

// Example 1: Spawning threads
fn main() {
    let handle = thread::spawn(|| {
        for i in 1..10 {
            println!("Thread: {}", i);
        }
    });
    
    for i in 1..5 {
        println!("Main: {}", i);
    }
    
    handle.join().unwrap();  // Wait for thread
}

// Example 2: Message passing (channels)
fn message_passing() {
    let (tx, rx) = mpsc::channel();
    
    thread::spawn(move || {
        let msg = String::from("Hello from thread");
        tx.send(msg).unwrap();
        // msg is moved, can't use here
    });
    
    let received = rx.recv().unwrap();
    println!("Received: {}", received);
}

// Example 3: Shared state with Mutex
fn shared_state() {
    let counter = Arc::new(Mutex::new(0));
    let mut handles = vec![];
    
    for _ in 0..10 {
        let counter = Arc::clone(&counter);
        let handle = thread::spawn(move || {
            let mut num = counter.lock().unwrap();
            *num += 1;
        });
        handles.push(handle);
    }
    
    for handle in handles {
        handle.join().unwrap();
    }
    
    println!("Result: {}", *counter.lock().unwrap());
}
```

### Rust Concurrency Guarantees

The compiler prevents:
- **Data races** - Can't have multiple mutable references
- **Dangling pointers** - Ownership ensures valid data
- **Deadlocks** - Still possible, but harder to create accidentally

---

## 4.4 Python: Asyncio & Multi-processing

### Asyncio

```python
import asyncio

async def fetch_data(url):
    print(f"Fetching {url}...")
    await asyncio.sleep(1)  # Simulates network delay
    return f"Data from {url}"

async def main():
    # Run concurrently
    urls = ['url1', 'url2', 'url3']
    tasks = [fetch_data(url) for url in urls]
    results = await asyncio.gather(*tasks)
    print(results)

# Run the event loop
asyncio.run(main())
```

### Multi-processing (for CPU-bound tasks)

```python
from multiprocessing import Pool

def process_number(n):
    return n * n

if __name__ == '__main__':
    with Pool(4) as p:  # 4 processes
        results = p.map(process_number, range(10))
    print(results)
```

### When to Use What in Python

| Approach | Use Case | Overhead |
|----------|----------|----------|
| **Asyncio** | I/O-bound (network, file) | Low |
| **Threading** | I/O-bound (GIL limits CPU) | Low |
| **Multi-processing** | CPU-bound | High |

---

## Comparison Table

| Feature | JavaScript | Go | Rust | Python |
|---------|-----------|-----|------|---------|
| **Model** | Event Loop | Goroutines | OS Threads | Asyncio/Processes |
| **Memory Safety** | GC | GC | Compile-time | GC |
| **Ease of Use** | Easy | Easy | Hard | Medium |
| **Performance** | Medium | High | Very High | Medium |
| **Use Case** | Web servers | Microservices | Systems | Data processing |

---

## Chapter Summary

- **JavaScript:** Single-threaded with event loop - great for I/O
- **Go:** Goroutines are lightweight - spawn thousands easily
- **Rust:** Fearless concurrency with ownership - compile-time safety
- **Python:** Asyncio for I/O, multi-processing for CPU tasks

**Key Takeaway:** Understanding concurrency in all four languages prepares you for any backend challenge, from web servers to data processing pipelines.
