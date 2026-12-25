---
title: "PC10"
category: "forensics"
points: 150
tag: "FIA"
status: "in_progress"
date: "2026-12-25"
tools: ["exiftool","steghide","zsteg","git"]
---

# PC10 (Forensics · 100 pts)
***Tổng quan: Nhận được một ổ đĩa có một số thư mục như: /home, /otp, /var, README.TXT (Hệ thống vừa bị xâm nhập và dữ liệu quan trọng đã bị chia làm 4 mảnh, rải rác khắp các thư mục sao lưu, nhật ký và mã nguồn.
Nhiệm vụ của bạn: Tìm đủ 4 mảnh và ghép lại theo đúng định dạng FIA{...})***
Tiến hành kiểm tra sơ bộ toàn bộ folder

#1. Kiểm tra ```/home``` (Xem xét thông thường)
Kiểm tra thư mục ```/home/kali/.config```, tim thấy file ```/.secret_part1```, nội dung 
```text
part 1/4: FIA{Th1s_1s_1
```
#2. Kiểm tra ```/otp/backup```, tìm thấy ảnh ```avatar.jpg```  (EXIF TOOL) 
```bash
"C:\Users\ADMIN\Downloads\exiftool-13.66_64\exiftool-13.66_64\exiftool.exe" "C:\Users\ADMIN\Desktop\CTF\PC010\PC10\opt\backup\avatar.jpg"
```
Trong user comment tìm thấy được đoạn mã base-64 
```VUdGeWRDQXpMelE2WkRGMWJWOW1NSEl6Ym5NeFkzTmZDZz09Cg==```
Giải mã lần 1, được: ```UGFydCAzLzQ6ZDF1bV9mMHIzbnMxY3NfCg==```
Thử giải mã tiếp thêm lần nữa vì vẫn còn dấu hiệu có thể giải mã tiếp 
Kết quả 
```text
Part 3/4:d1um_f0r3ns1cs_
``` 
#3. Kiểm tra thư mục ```/var``` (Xem xét thông thường)
vào folder log/app_logs, tìm thấy 2 file log đó là ```access_99.log _c``` và ```access_99.log```, có thể ```access_99.log _c``` là file coppy từ file ```access_99.log```
Nội dung cả hai đều là 
```text
Part 2/4: th3_m4
```
#4. Kiểm tra thư mục /srv/webapp
Bên trong là file ```index.html``` và 1 folder ```.git```
Xem thử log của git 
```
text
0000000000000000000000000000000000000000 f52e035b0035776a08687ddea74c22dffba23be4 FIA_PC10 <FIA_PC10@fia.local> 1798073668 +0000	commit (initial): Initial commit: add secret key
f52e035b0035776a08687ddea74c22dffba23be4 448942c4fcb74ab2238faa6d4455bab361b22549 FIA_PC10 <FIA_PC10@fia.local> 1798073747 +0000	commit: Initial commit: add secret key
448942c4fcb74ab2238faa6d4455bab361b22549 cf4bea22c9f245b9c1c78d6ee5041525e327db68 FIA_PC10 <FIA_PC10@fia.local> 1798073793 +0000	commit: Security fix: remove sensitive key and add homepage
```
Xem lại commit đầu tiên và nội dung của nó: 

```bash
git -C "C:\Users\ADMIN\Desktop\CTF\PC010\PC10\srv\web_app" show <f52e035b0035776a08687ddea74c22dffba23be4>
```
Kết quả: ```+Part 4/4: CTF}```
Tạo được chuỗi, 
```FIA{Th1s_1s_1_th3_m4d1um_f0r3ns1cs_CTF}```, tuy nhiên khi nộp thì kết quả vẫn chưa đủ. Thử với git commit tiếp theo 
```bash
git -C "C:\Users\ADMIN\Desktop\CTF\PC010\PC10\srv\web_app" show <448942c4fcb74ab2238faa6d4455bab361b22549>
```
Kết quả: 
```text
+Part 4/4: CTF_f0r_n3wbi3}
```
Vậy flag là: ```FIA{Th1s_1s_1_th3_m4d1um_f0r3ns1cs_CTF_f0r_n3wbi3}```



## 5. Bài học rút ra
- Ghi chú kỹ thuật hoặc công cụ mới học được từ bài này.
