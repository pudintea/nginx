# KONFIGURASI REVERSE PROXY NGINX 1.30.6 STABLE

FIle ada di 
/etc/nginx/conf.d/
```
cd /etc/nginx/conf.d/
```
Pengaturan untuk Upgrade socket
```
nano upgrade-map.conf
```
Masukan :
```
map $http_upgrade $connection_upgrade {
    default upgrade;
    '' close;
}
```

Buat RealIP Cloudflare
```
nano cloudflare-realip.conf
```
Masukan ini :
```
# Cloudflare real IP ranges
# Tujuan: log nginx & fail2ban melihat IP pengunjung asli, bukan IP edge Cloudflare
# Sumber: https://www.cloudflare.com/ips-v4 & /ips-v6 (update manual bila berubah)
set_real_ip_from 173.245.48.0/20;
set_real_ip_from 103.21.244.0/22;
set_real_ip_from 103.22.200.0/22;
set_real_ip_from 103.31.4.0/22;
set_real_ip_from 141.101.64.0/18;
set_real_ip_from 108.162.192.0/18;
set_real_ip_from 190.93.240.0/20;
set_real_ip_from 188.114.96.0/20;
set_real_ip_from 197.234.240.0/22;
set_real_ip_from 198.41.128.0/17;
set_real_ip_from 162.158.0.0/15;
set_real_ip_from 104.16.0.0/13;
set_real_ip_from 104.24.0.0/14;
set_real_ip_from 172.64.0.0/13;
set_real_ip_from 131.0.72.0/22;
# IP V6
set_real_ip_from 2400:cb00::/32;
set_real_ip_from 2606:4700::/32;
set_real_ip_from 2803:f800::/32;
set_real_ip_from 2405:b500::/32;
set_real_ip_from 2405:8100::/32;
set_real_ip_from 2a06:98c0::/29;
set_real_ip_from 2c0f:f248::/32;

# Ambil IP asli pengunjung
real_ip_header CF-Connecting-IP;
real_ip_recursive on;
```
Atau bisa juga seperti ini
```
{
    for ip in $(curl -fsS https://www.cloudflare.com/ips-v4); do
        echo "set_real_ip_from $ip;"
    done

    for ip in $(curl -fsS https://www.cloudflare.com/ips-v6); do
        echo "set_real_ip_from $ip;"
    done

    echo "real_ip_header CF-Connecting-IP;"
    echo "real_ip_recursive on;"
} | sudo tee /etc/nginx/conf.d/cloudflare-realip.conf
```

Buat File :
```
nano web.pudin.eu.org.conf
```
Sekarang wajib ada .conf kaya apache, hehehe

Masukan :
```
server {
    listen 80;
    server_name web.pudin.eu.org;

    # Redirect HTTP ke HTTPS
    return 301 https://$host$request_uri;
}

server {
    listen 443 ssl;
    http2 on;
    server_name web.pudin.eu.org;
    client_max_body_size 64M;

    # Sertifikat SSL dari Cloudflare
    ssl_certificate     /etc/cloudflare/pudin.eu.org.pem;
    ssl_certificate_key /etc/cloudflare/pudin.eu.org.key;

    # Optimasi Keamanan SSL
    ssl_protocols TLSv1.2 TLSv1.3;
    ssl_ciphers HIGH:!aNULL:!MD5;
    ssl_prefer_server_ciphers on;
    # add_header Strict-Transport-Security "max-age=31536000" always;
    add_header Strict-Transport-Security "max-age=31536000; includeSubDomains; preload" always;

    # Hilangkan informasi server dari header
    server_tokens off;
    proxy_hide_header Server;
    add_header X-Frame-Options "SAMEORIGIN" always;
    add_header X-Content-Type-Options "nosniff" always;
    add_header X-XSS-Protection "1; mode=block" always;

    location / {
        # Rate Limit
        limit_req zone=general_limit burst=60 nodelay;
        limit_conn connection_limit 60;

        # Ganti port 3000 dengan port tempat aplikasi backend Anda berjalan
        proxy_pass http://127.0.0.1:3000;

        # Meneruskan informasi klien ke server backend
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $remote_addr;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_set_header X-Forwarded-Host $host;
        proxy_set_header X-Forwarded-Port $server_port;

        # WebSocket support
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection $connection_upgrade;

        # Timeout
        proxy_connect_timeout 10s;
        proxy_send_timeout 120s;
        proxy_read_timeout 120s;
    }
}
```


## Mengelola Nginx setelah instalasi
Perintah yang paling sering digunakan:

### Memeriksa konfigurasi
```
sudo nginx -t
```
### Reload konfigurasi tanpa menghentikan layanan
```
sudo nginx -s reload
sudo systemctl reload nginx
```
### Restart layanan
```
sudo systemctl restart nginx
```
### Melihat log error secara langsung
```
sudo tail -f /var/log/nginx/error.log
```
### Memperbarui paket dari repository
```
sudo apt update && sudo apt install --only-upgrade nginx
```
### Lihat Log Nginx
```
sudo journalctl -u nginx -n 50 --no-pager
```

## Hardening Reverse Proxy
Firewall hanya membatasi koneksi jaringan. Nginx tetap harus mempunyai proteksi di tingkat HTTP.
Buat konfigurasi global, misalnya:
```
sudo nano /etc/nginx/conf.d/security.conf
```
Masukan :
```
# Hide Nginx version
server_tokens off;

# Limit request body
client_max_body_size 60m;

# Timeout protection
client_header_timeout 15s;
client_body_timeout 15s;
send_timeout 30s;

# Basic rate limiting
limit_req_zone $binary_remote_addr
    zone=general_limit:10m
    rate=10r/s;

# Connection limiting
limit_conn_zone $binary_remote_addr
    zone=connection_limit:10m;
```
## Cara Cek real Ip Cloudflare sudah berjalan atau belum
buat sementara endpoint untuk melihat IP yang dikenali Nginx

Tambahkan ini di salah satu konfigurasi di /etc/nginx/conf.d/salahsatuconfig.conf
```
    location = /check-ip {
        default_type text/plain;
        return 200 "$remote_addr\n";
    }
```
Bisa aksess menggunakan 
```
curl https://namadomainya.com/check-ip

curl -s https://namadomainya.com/check-ip
```
atau langsung di browser
```
https://namadomainya.com/check-ip
```
Hasilnya harus menunjukkan IP publik Anda sendiri, bukan IP Cloudflare.

## Menerapkan Ratelimit di Nginx
Satu catatan keamanan penting: jika menggunakan Cloudflare, jangan langsung menggunakan $binary_remote_addr sebelum mengatur set_real_ip_from dan real_ip_header dengan benar. Kalau tidak, seluruh pengunjung bisa terbaca sebagai satu IP Cloudflare dan terkena rate limit bersama-sama.

Saran saya: mulai dari rate limit Nginx terlebih dahulu, lalu integrasikan Fail2ban setelah log-nya tervalidasi. Ini lebih mudah untuk troubleshooting dan mengurangi risiko salah blokir.

### 1. Konfigurasi rate limit di Nginx
Setelah Hasilnya menunjukan IP publik Anda sendiri, bukan IP Cloudflare, Buka file konfigurasi utama Nginx:
```
sudo nano /etc/nginx/nginx.conf
```
Tambahkan konfigurasi berikut di dalam blok http { }, bukan di dalam server { }.
```
http {

    # Rate limit untuk endpoint login
    limit_req_zone $binary_remote_addr
        zone=login_limit:10m
        rate=5r/m;

    # Rate limit untuk API
    limit_req_zone $binary_remote_addr
        zone=api_limit:10m
        rate=10r/s;

    # Rate limit untuk halaman umum
    limit_req_zone $binary_remote_addr
        zone=general_limit:10m
        rate=30r/s;

    # Konfigurasi lainnya...
}
```
Penjelasan:

|Parameter | Fungsi|
|---------|------|
|$binary_remote_addr | Identifikasi berdasarkan IP client|
|zone=login_limit:10m | Memori penyimpanan counter|
|rate=5r/m | Maksimal rata-rata 5 request/menit|
|rate=10r/s | Maksimal rata-rata 10 request/detik|
|rate=30r/s | Maksimal rata-rata 30 request/detik|

### 2. Terapkan pada endpoint login
Contohnya website memiliki endpoint /login.

Di dalam blok server { }, tambahkan:
```
server {
    listen 80;
    server_name example.com;

    location = /login {
        limit_req zone=login_limit burst=3 nodelay;
        limit_req_status 429;
        proxy_pass http://127.0.0.1:3000;
    }
}
```
Dengan konfigurasi tersebut:
- Request login dibatasi rata-rata 5 request per menit per IP.
- Tersedia toleransi burst sebanyak 3 request.
- Request yang melebihi batas akan menerima HTTP 429.
- nodelay membuat request burst yang masih diperbolehkan diproses langsung.
Catatan: burst=3 bukan berarti pengguna mendapat tambahan tiga request setiap menit. Itu adalah kapasitas antrean burst.

### 3. Terapkan pada API
Contoh endpoint API:
```
location /api/ {
    limit_req zone=api_limit burst=20 nodelay;
    limit_req_status 429;
    proxy_pass http://127.0.0.1:3000;
}
```
API mendapatkan batas rata-rata 10 request per detik per IP dengan toleransi burst 20 request.

### 4. Terapkan pada halaman umum
```
location / {
    limit_req zone=general_limit burst=50 nodelay;
    limit_req_status 429;
    proxy_pass http://127.0.0.1:3000;
}
```
Untuk halaman umum, batasnya lebih longgar agar pengguna normal tidak mudah terkena pembatasan.

### 5. Buat custom log untuk monitoring
Tambahkan di dalam blok http { }:
```
sudo nano /etc/nginx/nginx.conf
```
```
log_format rate_limit
    '$remote_addr '
    'proxy=$realip_remote_addr '
    '[$time_local] '
    '"$request" '
    'status=$status '
    'limit_req=$limit_req_status '
    'host=$host';
access_log /var/log/nginx/rate-limit.log rate_limit;
```
Contoh Lengkapnya :
```
http {
    # ==========================
    # RATE LIMIT ZONE
    # ==========================

    limit_req_zone $binary_remote_addr
        zone=login_limit:10m
        rate=5r/m;

    limit_req_zone $binary_remote_addr
        zone=api_limit:10m
        rate=10r/s;

    limit_req_zone $binary_remote_addr
        zone=general_limit:10m
        rate=30r/s;


    # ==========================
    # RATE LIMIT LOG
    # ==========================

    log_format rate_limit
        '$remote_addr '
        'proxy=$realip_remote_addr '
        '[$time_local] '
        '"$request" '
        'status=$status '
        'limit_req=$limit_req_status '
        'host=$host';
    access_log /var/log/nginx/rate-limit.log rate_limit;


    # Konfigurasi lainnya
    include /etc/nginx/conf.d/*.conf;
    include /etc/nginx/sites-enabled/*;

}
```
Nantinya kita bisa melihat request yang terkena rate limit.

Kemudian monitoring:
```
sudo tail -f /var/log/nginx/rate-limit.log
```
Jika hanya ingin melihat request yang ditolak:
```
sudo grep 'REJECTED' /var/log/nginx/rate-limit.log
```
Melihat jumlah request yang ditolak:
```
sudo grep -c 'REJECTED' /var/log/nginx/rate-limit.log
```

Contoh:
```
192.168.1.10 - [01/Jan/2027:10:00:00]
"POST /login HTTP/1.1" 429 limit_req=REJECTED
```
Status yang bisa muncul:
- PASSED: request normal.
- DELAYED: request ditunda.
- REJECTED: request ditolak.
- DELAYED_DRY_RUN: simulasi request yang seharusnya ditunda.
- REJECTED_DRY_RUN: simulasi request yang seharusnya ditolak.

6. Test dan reload Nginx
Sebelum menerapkan konfigurasi:
```
sudo nginx -t
```
Jika hasilnya OK:
```
sudo systemctl reload nginx
```
Monitoring:
```
sudo tail -f /var/log/nginx/rate-limit.log
```
### Contoh Penerapan pada Virtualhost
```
server {

    listen 443 ssl;
    server_name example.com;

    # Login
    location = /login {
        limit_req zone=login_limit burst=3 nodelay;
        limit_req_status 429;

        # Konfigurasi aplikasi Anda
    }

    # API
    location /api/ {
        limit_req zone=api_limit burst=20 nodelay;
        limit_req_status 429;

        # Konfigurasi aplikasi Anda
    }

    # Halaman umum
    location / {
        limit_req zone=general_limit burst=50 nodelay;
        limit_req_status 429;

        # Konfigurasi aplikasi Anda
    }
}
```

### Agar configurasi tidak berulang, Menggunakan include (rekomendasi)
Buat Folder dulu
```
mkdir -d /etc/nginx/snippets
```
Buat snippeets khusus
```
nano /etc/nginx/snippets/app1-backend.conf
```
Masukan kode nya dan arahkan ke server backend
```
# Ganti port 3000 dengan port tempat aplikasi backend Anda berjalan
proxy_pass http://127.0.0.1:3000;

# Meneruskan informasi klien ke server backend
proxy_set_header Host $host;
proxy_set_header X-Real-IP $remote_addr;
proxy_set_header X-Forwarded-For $remote_addr;
proxy_set_header X-Forwarded-Proto $scheme;
proxy_set_header X-Forwarded-Host $host;
proxy_set_header X-Forwarded-Port $server_port;

# WebSocket support
proxy_http_version 1.1;
proxy_set_header Upgrade $http_upgrade;
proxy_set_header Connection $connection_upgrade;

# Timeout
proxy_connect_timeout 10s;
proxy_send_timeout 120s;
proxy_read_timeout 120s;
```
Kemudian konfigurasi virtualhost
```
# Halaman login
location = /login {

    limit_req zone=general_limit burst=50 nodelay;
    limit_req_status 429;

    include /etc/nginx/snippets/app1-backend.conf;
}

# Proses autentikasi
location = /login/verifikasi {

    limit_req zone=login_limit burst=3 nodelay;
    limit_req_status 429;

    include /etc/nginx/snippets/app1-backend.conf;
}


# Halaman dan endpoint lainnya
location / {

    limit_req zone=general_limit burst=50 nodelay;
    limit_req_status 429;

    include /etc/nginx/snippets/app1-backend.conf;
}
```

## BY PUDIN SAEPUDIN
