# Chapter 3: Networking & Communication

ব্যাকএন্ড মানেই হলো অন্যের সাথে কথা বলা।

---

## 3.1 HTTP/HTTPS & WebSockets

### HTTP Status Codes

| Category | Range | Meaning |
|----------|-------|---------|
| **Success** | 2xx | Request succeeded |
| **Client Error** | 4xx | Client made a mistake |
| **Server Error** | 5xx | Server encountered error |

**Common Codes:**
- `200 OK` - Success
- `201 Created` - Resource created
- `400 Bad Request` - Invalid input
- `401 Unauthorized` - Not authenticated
- `403 Forbidden` - No permission
- `404 Not Found` - Resource doesn't exist
- `500 Internal Server Error` - Server crash
- `502 Bad Gateway` - Upstream error

### HTTP Methods

| Method | Use Case | Idempotent |
|--------|----------|------------|
| **GET** | Fetch data | Yes |
| **POST** | Create resource | No |
| **PUT** | Update (full) | Yes |
| **PATCH** | Update (partial) | No |
| **DELETE** | Remove resource | Yes |

### Examples in All Languages

```javascript
// JavaScript (Express.js)
const express = require('express');
const app = express();

app.get('/users/:id', async (req, res) => {
    const user = await db.getUser(req.params.id);
    if (!user) {
        return res.status(404).json({ error: 'User not found' });
    }
    res.json(user);
});

app.post('/users', async (req, res) => {
    const newUser = await db.createUser(req.body);
    res.status(201).json(newUser);
});
```

```python
# Python (FastAPI)
from fastapi import FastAPI, HTTPException
from pydantic import BaseModel

app = FastAPI()

class User(BaseModel):
    name: str
    email: str

@app.get("/users/{user_id}")
async def get_user(user_id: int):
    user = await db.get_user(user_id)
    if not user:
        raise HTTPException(status_code=404, detail="User not found")
    return user

@app.post("/users", status_code=201)
async def create_user(user: User):
    new_user = await db.create_user(user)
    return new_user
```

```go
// Go (Gin or standard net/http)
package main

import (
    "net/http"
    "github.com/gin-gonic/gin"
)

type User struct {
    ID    int    `json:"id"`
    Name  string `json:"name"`
    Email string `json:"email"`
}

func main() {
    r := gin.Default()
    
    r.GET("/users/:id", func(c *gin.Context) {
        id := c.Param("id")
        user, err := db.GetUser(id)
        if err != nil {
            c.JSON(http.StatusNotFound, gin.H{"error": "User not found"})
            return
        }
        c.JSON(http.StatusOK, user)
    })
    
    r.POST("/users", func(c *gin.Context) {
        var user User
        if err := c.ShouldBindJSON(&user); err != nil {
            c.JSON(http.StatusBadRequest, gin.H{"error": err.Error()})
            return
        }
        newUser, _ := db.CreateUser(user)
        c.JSON(http.StatusCreated, newUser)
    })
    
    r.Run()
}
```

```rust
// Rust (Actix-web)
use actix_web::{get, post, web, App, HttpResponse, HttpServer, Result};
use serde::{Deserialize, Serialize};

#[derive(Serialize, Deserialize)]
struct User {
    id: Option<i32>,
    name: String,
    email: String,
}

#[get("/users/{id}")]
async fn get_user(id: web::Path<i32>) -> Result<HttpResponse> {
    match db::get_user(id.into_inner()).await {
        Some(user) => Ok(HttpResponse::Ok().json(user)),
        None => Ok(HttpResponse::NotFound().json("User not found")),
    }
}

#[post("/users")]
async fn create_user(user: web::Json<User>) -> Result<HttpResponse> {
    let new_user = db::create_user(user.into_inner()).await;
    Ok(HttpResponse::Created().json(new_user))
}

#[actix_web::main]
async fn main() -> std::io::Result<()> {
    HttpServer::new(|| {
        App::new()
            .service(get_user)
            .service(create_user)
    })
    .bind("127.0.0.1:8080")?
    .run()
    .await
}
```

### WebSockets

**When to use:**
- Real-time data (chat, notifications)
- Live updates (stock prices, sports scores)
- Bidirectional communication

```javascript
// JavaScript WebSocket (Client)
const ws = new WebSocket('ws://localhost:8080');

ws.onopen = () => {
    ws.send(JSON.stringify({ type: 'subscribe', channel: 'prices' }));
};

ws.onmessage = (event) => {
    const data = JSON.parse(event.data);
    console.log('Received:', data);
};
```

---

## 3.2 API Architectures

### REST (Representational State Transfer)

**Characteristics:**
- Stateless
- Resource-based URLs
- Standard HTTP methods
- JSON/XML responses

**Example:**
```
GET    /users          → List all users
GET    /users/123      → Get user 123
POST   /users          → Create new user
PUT    /users/123      → Update user 123
DELETE /users/123      → Delete user 123
```

**When to use:**
- সাধারণ ব্যবহারের জন্য
- Public APIs
- Simple CRUD operations

### gRPC

**Characteristics:**
- Protocol Buffers (binary format)
- HTTP/2 transport
- Streaming support
- Strongly typed
- Language agnostic

**When to use:**
- Go এবং Rust-এ মাইক্রোসার্ভিস তৈরির সময় এটি অনেক ফাস্ট
- Internal microservices
- High-performance requirements
- Polyglot environments

```protobuf
// Protocol Buffer definition
syntax = "proto3";

service UserService {
    rpc GetUser (UserRequest) returns (User);
    rpc ListUsers (Empty) returns (UserList);
}

message UserRequest {
    int32 id = 1;
}

message User {
    int32 id = 1;
    string name = 2;
    string email = 3;
}

message UserList {
    repeated User users = 1;
}
```

```go
// Go gRPC Server
package main

import (
    "context"
    "log"
    "net"
    pb "user-service/proto"
    "google.golang.org/grpc"
)

type server struct {
    pb.UnimplementedUserServiceServer
}

func (s *server) GetUser(ctx context.Context, req *pb.UserRequest) (*pb.User, error) {
    // Fetch user from database
    return &pb.User{Id: req.Id, Name: "John", Email: "john@example.com"}, nil
}

func main() {
    lis, err := net.Listen("tcp", ":50051")
    if err != nil {
        log.Fatalf("failed to listen: %v", err)
    }
    s := grpc.NewServer()
    pb.RegisterUserServiceServer(s, &server{})
    log.Printf("server listening at %v", lis.Addr())
    if err := s.Serve(lis); err != nil {
        log.Fatalf("failed to serve: %v", err)
    }
}
```

### GraphQL

**Characteristics:**
- Single endpoint
- Client specifies what data to fetch
- Strongly typed schema
- Reduces over-fetching

**When to use:**
- যখন ফ্রন্টএন্ডকে সুনির্দিষ্ট ডাটা দিতে হয়
- Complex data relationships
- Mobile apps (reduce payload)
- Multiple frontend clients

```graphql
# GraphQL Schema
type User {
    id: ID!
    name: String!
    email: String!
    posts: [Post!]!
}

type Post {
    id: ID!
    title: String!
    content: String!
    author: User!
}

type Query {
    user(id: ID!): User
    users: [User!]!
}

type Mutation {
    createUser(name: String!, email: String!): User!
}
```

```javascript
// JavaScript (Apollo Server)
const { ApolloServer, gql } = require('apollo-server');

const typeDefs = gql`
    type User {
        id: ID!
        name: String!
        email: String!
    }
    
    type Query {
        user(id: ID!): User
        users: [User!]!
    }
`;

const resolvers = {
    Query: {
        user: (_, { id }) => db.getUser(id),
        users: () => db.getAllUsers(),
    },
};

const server = new ApolloServer({ typeDefs, resolvers });
server.listen().then(({ url }) => {
    console.log(`Server ready at ${url}`);
});
```

### Comparison

| Feature | REST | gRPC | GraphQL |
|---------|------|------|---------|
| Format | JSON | Protocol Buffers | JSON |
| Speed | Medium | Fast | Medium |
| Learning curve | Low | High | Medium |
| Browser support | Excellent | Requires proxy | Excellent |
| Streaming | Limited | Built-in | Subscriptions |
| Use case | General | Microservices | Frontend-specific |

---

## Chapter Summary

- **HTTP:** Status codes and methods define API behavior
- **REST:** Simple, standard, widely supported
- **gRPC:** Fast, efficient, for microservices
- **GraphQL:** Flexible, reduces over-fetching

**Key Takeaway:** Choose the right protocol based on your use case. REST for general use, gRPC for speed, GraphQL for frontend flexibility.
