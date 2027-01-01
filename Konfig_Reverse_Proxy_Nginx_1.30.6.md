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





## BY PUDIN SAEPUDIN
