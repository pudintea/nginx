# Nginx dapat dikombinasikan dengan Fail2ban untuk mendeteksi aktivitas brute-force secara otomatis
Ya, bisa banget. Nginx dapat dikombinasikan dengan Fail2ban untuk mendeteksi aktivitas brute-force secara otomatis. Ketika ada IP yang melakukan percobaan login berulang kali dan memenuhi kriteria tertentu, Fail2ban akan langsung melakukan ban terhadap IP tersebut menggunakan firewall (iptables/nftables).

Bahkan, kita bisa membuat filter khusus berdasarkan access log Nginx.

1. Arsitektur Nginx + Fail2ban

Client / Attacker

Melakukan percobaan login berulang kali

Nginx

Mencatat request ke access.log

Fail2ban

Menganalisis log menggunakan filter Regex

Firewall Ban IP

IP diblokir otomatis

2. Contoh konfigurasi Fail2ban

Misalnya kita ingin mendeteksi brute-force pada endpoint:

- /login
- /wp-login.php
- /admin/login

Buat file filter:
```
nano /etc/fail2ban/filter.d/nginx-bruteforce.conf
```
Masukan
```
[Definition]

failregex = ^<HOST> .* "(POST|GET) /(login|wp-login\.php|admin/login)(\?.*)? HTTP/.*" (401|403|429) 

ignoreregex =
```
Regex di atas mendeteksi request ke endpoint tersebut dengan HTTP status 401, 403, atau 429.

Catatan: Regex perlu disesuaikan dengan format access log Nginx yang digunakan.

3. Buat konfigurasi Jail

Buat file:
```
nano /etc/fail2ban/jail.d/nginx-bruteforce.local
```
masukan :
```
[nginx-bruteforce]

enabled  = true
filter   = nginx-bruteforce
logpath  = /var/log/nginx/access.log

maxretry = 5
findtime = 60
bantime  = 3600

action = %(action_)s
```
Artinya:

|Parameter | Fungsi|
|---------|------|
|maxretry | Maksimal 5 percobaan|
|findtime | Dalam rentang 60 detik|
|bantime | IP diblokir selama 1 jam|
|logpath | Sumber log Nginx|

4. Aktifkan dan cek
```
sudo fail2ban-client reload
```
Cek status jail:
```
sudo fail2ban-client status nginx-bruteforce
```
Melihat IP yang diblokir:
```
sudo fail2ban-client get nginx-bruteforce banip
```
5. Bisa dibuat lebih advanced

Saya menyarankan beberapa filter terpisah supaya deteksi lebih akurat:

|Jail | Deteksi|
|---------|------|
|nginx-login | Brute-force login|
|nginx-404 | Scanning URL berulang|
|nginx-badbots | Bot mencurigakan|
|nginx-limit-req | Request berlebihan|
|nginx-xmlrpc | Percobaan akses XML-RPC WordPress|

Penting: HTTP 401/403 saja belum tentu menandakan brute-force. Sebaiknya filter hanya menghitung endpoint autentikasi, bukan seluruh request gagal. Pastikan juga Nginx mencatat IP client asli dengan benar jika berada di belakang Cloudflare atau reverse proxy.

Saya ingin tahu satu hal

Nginx yang digunakan untuk aplikasi apa?

- A. WordPress
- B. Laravel / PHP
- C. Reverse Proxy (banyak domain atau aplikasi)
- D. API Server
- E. Web server biasa (hosting banyak website)

Dengan mengetahui jenis aplikasi, saya bisa buatkan konfigurasi Fail2ban yang lebih optimal, termasuk regex deteksi brute-force, scanning bot, dan auto-ban IP tanpa terlalu banyak false positive.

### Pudin Saepudin
