# Docker বেসিকস

Docker হল containerization platform যা application container-এ package করে।

---

## কেন Docker?

- **Consistency** - ডেভেলপমেন্ট ও প্রোডাকশন একই
- **Isolation** - অ্যাপ আলাদা এনভায়রনমেন্টে চলে
- **Portability** - যেকোনো মেশিনে রান করা যায়
- **Efficiency** - VM থেকে লাইটওয়েট
- **Scalability** - সহজে scale করা যায়

---

## Docker vs VM

| ফিচার | VM | Docker |
|--------|-----|--------|
| **OS** | পুরো OS দরকার | হোস্ট OS শেয়ার |
| **সাইজ** | GB | MB |
| **স্টার্টআপ** | মিনিট | সেকেন্ড |
| **ওভারহেড** | হাই | লো |
| **isolation** | সম্পূর্ণ | process level |

---

## Docker কনসেপ্ট

### ইমেজ (Image)
- অ্যাপ্লিকেশনের টেমপ্লেট
- রিড-অনলি
- লেয়ারড (OS + রানটাইম + অ্যাপ)

### container
- ইমেজ থেকে তৈরি রানিং ইন্স্ট্যান্স
- রাইটেবল
- isolated environment

### Dockerfile
- ইমেজ তৈরির রেসিপি
- ইনস্ট্রাকশন সেট

---

## বেসিক কমান্ড

```bash
# Docker ইনস্টল চেক
docker --version

# ইমেজ সার্চ
docker search nginx
docker search python

# ইমেজ পুল
docker pull nginx:latest
docker pull python:3.11

# ইমেজ লিস্ট
docker images

# container run
docker run nginx
docker run -d nginx                    # ব্যাকগ্রাউন্ডে
docker run -p 8080:80 nginx           # পোর্ট ম্যাপ
docker run --name my-nginx nginx      # নাম দিয়ে

# container list
docker ps
docker ps -a                         # সব (স্টপড সহ)

# container stop
docker stop container_id
docker kill container_id

# container delete
docker rm container_id
docker rm -f container_id            # ফোর্স

# ইমেজ ডিলিট
docker rmi image_id
docker rmi -f image_id
```

---

## Dockerfile উদাহরণ

```dockerfile
# বেস ইমেজ
FROM node:18-alpine

# ওয়ার্কিং ডিরেক্টরি
WORKDIR /app

# ফাইল কপি
COPY package*.json ./

# ডিপেনডেন্সি ইনস্টল
RUN npm install

# সোর্স কোড কপি
COPY . .

# এনভায়রনমেন্ট ভেরিয়েবল
ENV NODE_ENV=production

# পোর্ট এক্সপোজ
EXPOSE 3000

# স্টার্ট কমান্ড
CMD ["npm", "start"]
```

---

## ইমেজ বিল্ড

```bash
# Dockerfile থেকে ইমেজ বিল্ড
docker build -t my-app:1.0 .
docker build -t my-app:latest .

# বিল্ড অপ্টিমাইজেশন
docker build --no-cache -t my-app:latest .
```

---

## container interaction

```bash
# container-এ enter
docker exec -it container_id sh
docker exec -it container_id bash

# লগ দেখা
docker logs container_id
docker logs -f container_id          # ফলো করে

# ফাইল কপি
docker cp local.txt container_id:/path/
docker cp container_id:/path/file.txt local.txt
```

---

## ভলিউম মাউন্ট

```bash
# লোকাল ডিরেক্টরি মাউন্ট
docker run -v /local/path:/container/path nginx

# অ্যানোনিমাস ভলিউম
docker run -v /data nginx

# নামকৃত ভলিউম
docker volume create my-volume
docker run -v my-volume:/data nginx
```

---

## নেটওয়র্ক

```bash
# নেটওয়ার্ক লিস্ট
docker network ls

# নেটওয়ার্ক তৈরি
docker network create my-network

# কন্টেইনার নেটওয়ার্কে কানেক্ট
docker run --network my-network nginx
docker network connect my-network container_id
```

---

## কী শিখবেন

- Docker concept (image, container)
- Dockerfile লেখা
- ইমেজ বিল্ড ও পুশ
- ভলিউম মাউন্টিং
- নেটওয়ার্কিং
- ডিবাগিং কন্টেইনার
