# Linux ফান্ডামেন্টালস

Linux হল ডেভেলপারদের জন্য সবচেয়ে গুরুত্বপূর্ণ অপারেটিং সিস্টেম।

---

## কেন Linux?

- **ওপেন সোর্স** - ফ্রি, কাস্টমাইজেবল
- **সার্ভার স্ট্যান্ডার্ড** - অধিকাংশ সার্ভার Linux-এ চলে
- **ডেভেলপার ফ্রেন্ডলি** - শক্তিশালী CLI টুলস
- **কন্টেইনার** - Docker ও Kubernetes Linux-এ ভিত্তি করে
- **পারফরম্যান্স** - লাইটওয়েট, ফাস্ট

---

## বেসিক কমান্ড

```bash
# ফাইল ও ডিরেক্টরি
ls                    # ডিরেক্টরি লিস্ট
ls -la               # বিস্তারিত লিস্ট
cd /path/to/dir      # ডিরেক্টরি পরিবর্তন
pwd                  # বর্তমান ডিরেক্টরি
mkdir new_dir        # নতুন ডিরেক্টরি তৈরি
rm file.txt          # ফাইল ডিলিট
rm -r dir            # ডিরেক্টরি ডিলিট
cp file1 file2       # ফাইল কপি
mv file1 file2       # ফাইল মুভ/রিনেম
touch file.txt       # ফাইল তৈরি

# ফাইল কন্টেন্ট
cat file.txt         # ফাইল দেখা
less file.txt        # ফাইল পেজ করে দেখা
head -n 10 file.txt  # প্রথম ১০ লাইন
tail -n 10 file.txt  # শেষ ১০ লাইন
tail -f log.txt      # লাইভ লগ দেখা
```

---

## ফাইল পারমিশন

```bash
# পারমিশন দেখা
ls -l file.txt

# পারমিশন পরিবর্তন
chmod 755 file.txt    # rwxr-xr-x
chmod +x script.sh   # এক্সিকিউটেবল করা
chmod 644 file.txt    # rw-r--r--

# ওনার পরিবর্তন
chown user:group file.txt
```

**পারমিশন বোঝা:**
- `r` = read (4)
- `w` = write (2)
- `x` = execute (1)
- `755` = rwx(7) r-x(5) r-x(5)

---

## প্রসেস ম্যানেজমেন্ট

```bash
# রানিং প্রসেস দেখা
ps aux
top
htop                 # ইন্টারেক্টিভ প্রসেস ভিউয়ার

# প্রসেস কিল
kill 1234            # PID দিয়ে কিল
kill -9 1234         # ফোর্স কিল
pkill process_name   # নাম দিয়ে কিল

# ব্যাকগ্রাউন্ডে রান
command &
nohup command &     # লগআউটেও চালু থাকবে
```

---

## ডিস্ক ও মেমোরি

```bash
# ডিস্ক স্পেস
df -h                # ডিস্ক ইউসেজ
du -sh /path         # ডিরেক্টরি সাইজ

# মেমোরি
free -h              # RAM ইউসেজ
vmstat               # ভার্চুয়াল মেমোরি স্ট্যাটাস
```

---

## নেটওয়ার্ক

```bash
# কানেকশন চেক
ping google.com
curl https://example.com
wget https://example.com/file.zip

# পোর্ট চেক
netstat -tulpn
ss -tulpn

# IP দেখা
ip addr
ifconfig
```

---

## প্যাকেজ ম্যানেজমেন্ট (Ubuntu/Debian)

```bash
# প্যাকেজ আপডেট
sudo apt update
sudo apt upgrade

# প্যাকেজ ইনস্টল
sudo apt install package_name

# প্যাকেজ সার্চ
apt search package_name

# প্যাকেজ রিমুভ
sudo apt remove package_name
sudo apt purge package_name  # কনফিগ সহ
```

---

## প্যাকেজ ম্যানেজমেন্ট (CentOS/RHEL)

```bash
# প্যাকেজ আপডেট
sudo yum update

# প্যাকেজ ইনস্টল
sudo yum install package_name

# প্যাকেজ সার্চ
yum search package_name

# প্যাকেজ রিমুভ
sudo yum remove package_name
```

---

## ফাইল সার্চ

```bash
# ফাইল সার্চ
find /path -name "*.txt"
find /path -type d       # শুধু ডিরেক্টরি
find /path -type f       # শুধু ফাইল

# কন্টেন্ট সার্চ
grep "pattern" file.txt
grep -r "pattern" /path  # রিকার্সিভ
grep -i "pattern" file.txt  # case-insensitive
```

---

## সিস্টেম লগ

```bash
# সিস্টেম লগ দেখা
journalctl             # সব লগ
journalctl -u nginx    নির্দিষ্ট সার্ভিস
journalctl -f          # লাইভ লগ

# ট্রাডিশনাল লগ
tail -f /var/log/syslog
tail -f /var/log/nginx/access.log
```

---

## SSH ও রিমোট অ্যাক্সেস

```bash
# SSH কানেক্ট
ssh user@remote_host
ssh -p 2222 user@remote_host  # কাস্টম পোর্ট

# SSH কি জেনারেট
ssh-keygen -t rsa -b 4096

# SSH কি কপি
ssh-copy-id user@remote_host

# ফাইল কপি (SCP)
scp file.txt user@remote_host:/path/

# ফাইল সিঙ্ক (rsync)
rsync -avz /local/path/ user@remote:/remote/path/
```

---

## এনভায়রনমেন্ট ভেরিয়েবল

```bash
# এনভায়রনমেন্ট সেট
export PATH=$PATH:/new/path
export EDITOR=vim

# স্থায়ী করতে ~/.bashrc বা ~/.zshrc-এ যোগ করুন
echo 'export PATH=$PATH:/new/path' >> ~/.bashrc
source ~/.bashrc
```

---

## কী শিখবেন

- বেসিক কমান্ড লাইন অপারেশন
- ফাইল পারমিশন ও ওনারশিপ
- প্রসেস ম্যানেজমেন্ট
- সিস্টেম মনিটরিং
- নেটওয়ার্কিং বেসিক
- SSH ও রিমোট অ্যাক্সেস
