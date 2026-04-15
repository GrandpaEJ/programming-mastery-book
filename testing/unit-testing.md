# unit testing

unit testing হল code-এর ছোট অংশ আলাদাভাবে test করা।

---

## কেন unit testing?

- **bug আগে ধরা** - production-এ যাওয়ার আগে
- **refactoring সহজ** - পরিবর্তনে break কিনা যাচাই
- **documentation** - code কী করে তা বোঝায়
- **দ্রুত feedback** - তাৎক্ষণিক জানা যায়
- **confidence** - code পরিবর্তনে আত্মবিশ্বাস

---

## testing framework

| language | framework |
|----------|-----------|
| **JavaScript** | Jest, Mocha, Vitest |
| **Python** | pytest, unittest |
| **Go** | testing, testify |
| **Rust** | cargo test |

---

## basic example

### JavaScript (Jest)

```javascript
// math.js
function add(a, b) {
    return a + b;
}

function divide(a, b) {
    if (b === 0) throw new Error('Division by zero');
    return a / b;
}

module.exports = { add, divide };

// math.test.js
const { add, divide } = require('./math');

test('adds 1 + 2 to equal 3', () => {
    expect(add(1, 2)).toBe(3);
});

test('throws on division by zero', () => {
    expect(() => divide(1, 0)).toThrow('Division by zero');
});
```

### Python (pytest)

```python
# math.py
def add(a, b):
    return a + b

def divide(a, b):
    if b == 0:
        raise ValueError("Division by zero")
    return a / b

# test_math.py
def test_add():
    assert add(1, 2) == 3

def test_divide():
    with pytest.raises(ValueError):
        divide(1, 0)
```

### Go

```go
// math.go
package math

func Add(a, b int) int {
    return a + b
}

func Divide(a, b int) (int, error) {
    if b == 0 {
        return 0, errors.New("division by zero")
    }
    return a / b, nil
}

// math_test.go
package math

import "testing"

func TestAdd(t *testing.T) {
    result := Add(1, 2)
    if result != 3 {
        t.Errorf("Add(1, 2) = %d; want 3", result)
    }
}

func TestDivide(t *testing.T) {
    _, err := Divide(1, 0)
    if err == nil {
        t.Error("Expected error for division by zero")
    }
}
```

### Rust

```rust
// lib.rs
pub fn add(a: i32, b: i32) -> i32 {
    a + b
}

pub fn divide(a: i32, b: i32) -> Result<i32, &'static str> {
    if b == 0 {
        Err("division by zero")
    } else {
        Ok(a / b)
    }
}

#[cfg(test)]
mod tests {
    use super::*;

    #[test]
    fn test_add() {
        assert_eq!(add(1, 2), 3);
    }

    #[test]
    fn test_divide() {
        assert!(divide(1, 0).is_err());
    }
}
```

---

## test case লেখা

### preparation (AAA)
```
Arrange - data setup
Act - function call
Assert - result check
```

### উদাহরণ
```javascript
test('user can login with valid credentials', () => {
    // Arrange
    const user = { email: 'test@example.com', password: 'pass' };
    
    // Act
    const result = login(user);
    
    // Assert
    expect(result.success).toBe(true);
    expect(result.token).toBeDefined();
});
```

---

## test double (mock)

### কখন mock দরকার
- database call এড়াতে
- external API call এড়াতে
- slow operation এড়াতে

### JavaScript (Jest Mock)
```javascript
jest.mock('./api');

test('fetches user data', async () => {
    api.getUser.mockResolvedValue({ name: 'John' });
    
    const user = await fetchUser(1);
    
    expect(user.name).toBe('John');
});
```

---

## coverage

```bash
# coverage report
jest --coverage
pytest --cov
go test -cover
cargo test -- --nocapture
```

**target:**
- line coverage > 80%
- branch coverage > 70%
- function coverage > 90%

---

## কী শিখবেন

- testing framework
- test case লেখা
- mock ও stub ব্যবহার
- coverage measurement
- TDD (Test-Driven Development)
