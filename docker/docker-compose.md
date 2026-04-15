# Docker Compose

Docker Compose দিয়ে মাল্টিপল কন্টেইনার একসাথে ম্যানেজ করা যায়।

---

## কেন Docker Compose?

- **Multi-container** - একাধিক সার্ভিস একসাথে
- **Easy setup** - এক কমান্ডে সব চালু
- **Configuration** - YAML ফাইলে সব কনফিগ
- **Development** - লোকাল ডেভেলপমেন্টের জন্য আদর্শ

---

## docker-compose.yml উদাহরণ

```yaml
version: '3.8'

services:
  # Web Application
  web:
    build: .
    ports:
      - "3000:3000"
    environment:
      - NODE_ENV=development
      - DATABASE_URL=postgres://user:pass@db:5432/mydb
    volumes:
      - .:/app
      - /app/node_modules
    depends_on:
      - db
      - redis

  # PostgreSQL Database
  db:
    image: postgres:15
    environment:
      - POSTGRES_USER=user
      - POSTGRES_PASSWORD=pass
      - POSTGRES_DB=mydb
    volumes:
      - pgdata:/var/lib/postgresql/data
    ports:
      - "5432:5432"

  # Redis Cache
  redis:
    image: redis:7-alpine
    ports:
      - "6379:6379"
    volumes:
      - redisdata:/data

  # Nginx Reverse Proxy
  nginx:
    image: nginx:alpine
    ports:
      - "80:80"
    volumes:
      - ./nginx.conf:/etc/nginx/nginx.conf
    depends_on:
      - web

volumes:
  pgdata:
  redisdata:
```

---

## বেসিক কমান্ড

```bash
# সার্ভিস চালু
docker-compose up

# ব্যাকগ্রাউন্ডে চালু
docker-compose up -d

# সার্ভিস স্টপ
docker-compose down

# সার্ভিস রিস্টার্ট
docker-compose restart

# লগ দেখা
docker-compose logs
docker-compose logs -f web
docker-compose logs -f

# সার্ভিস স্ট্যাটাস
docker-compose ps

# সার্ভিস রিবিল্ড
docker-compose up --build

# স্কেল করা
docker-compose up -d --scale web=3
```

---

## সাধারণ সার্ভিস টেমপ্লেট

### Node.js App

```yaml
version: '3.8'

services:
  app:
    build: .
    ports:
      - "3000:3000"
    environment:
      - NODE_ENV=production
```

### Python App

```yaml
version: '3.8'

services:
  app:
    build: .
    command: python app.py
    ports:
      - "8000:8000"
```

### Go App

```yaml
version: '3.8'

services:
  app:
    build: .
    ports:
      - "8080:8080"
```

---

## ভলিউম ও নেটওয়ার্ক

```yaml
version: '3.8'

services:
  app:
    volumes:
      # লোকাল ভলিউম
      - ./data:/app/data
      # নামকৃত ভলিউম
      - app-data:/app/storage
    networks:
      - app-network

volumes:
  app-data:

networks:
  app-network:
    driver: bridge
```

---

## এনভায়রনমেন্ট ভেরিয়েবল

```yaml
version: '3.8'

services:
  app:
    environment:
      - API_KEY=${API_KEY}
      - DB_HOST=db
    env_file:
      - .env
```

`.env` ফাইল:
```
API_KEY=secret_key
DB_HOST=db
```

---

## ডেভেলপমেন্ট vs প্রোডাকশন

### ডেভেলমেন্ট
```yaml
version: '3.8'

services:
  app:
    build: .
    volumes:
      - .:/app
    environment:
      - NODE_ENV=development
```

### প্রোডাকশন
```yaml
version: '3.8'

services:
  app:
    image: my-app:latest
    restart: always
    environment:
      - NODE_ENV=production
```

---

## কী শিখবেন

- docker-compose.yml লেখা
- মাল্টিপল সার্ভিস অর্কেস্ট্রেশন
- ভলিউম ও নেটওয়ার্ক
- এনভায়রনমেন্ট ম্যানেজমেন্ট
- ডেভেলপমেন্ট ও প্রোডাকশন সেটআপ
