# VPS Deployment Guide - SomiVerse Backend

Bu rehber, SomiVerse Backend'i bir VPS'de çalıştırıp domain'inize bağlamak için adım adım talimatlar içerir.

## Gereksinimler

- Ubuntu 20.04+ veya Debian 11+ VPS
- Root veya sudo erişimi
- Domain adınızın DNS kayıtları yapılandırılmış olmalı (A record: `api.yourdomain.com` -> VPS IP)

## Adım 1: VPS'ye Bağlanın

```bash
ssh root@your-vps-ip
```

## Adım 2: Sistem Güncellemeleri

```bash
apt update && apt upgrade -y
```

## Adım 3: Docker ve Docker Compose Kurulumu

```bash
# Docker kurulumu
curl -fsSL https://get.docker.com -o get-docker.sh
sh get-docker.sh

# Docker Compose kurulumu
apt install docker-compose-plugin -y

# Docker servisini başlat
systemctl start docker
systemctl enable docker
```

## Adım 4: Nginx Kurulumu

```bash
apt install nginx -y
systemctl start nginx
systemctl enable nginx
```

## Adım 5: Certbot (SSL Sertifikası) Kurulumu

```bash
apt install certbot python3-certbot-nginx -y
```

## Adım 6: Projeyi VPS'ye Yükleyin

### Seçenek 1: Git ile (Önerilen)

```bash
# Git kurulumu
apt install git -y

# Projeyi klonlayın
cd /opt
git clone <your-repo-url> SomiVerseApp
cd SomiVerseApp/backend
```

### Seçenek 2: SCP ile

```bash
# Lokal makinenizden
scp -r backend/ root@your-vps-ip:/opt/somiverse-backend
ssh root@your-vps-ip
cd /opt/somiverse-backend
```

## Adım 7: Environment Variables Ayarlayın

```bash
# .env dosyasını oluşturun
cp env.example .env
nano .env
```

`.env` dosyasına gerekli değerleri girin:
```
SUPABASE_URL=your_supabase_url
SUPABASE_ANON_KEY=your_supabase_anon_key
PORT=4000
```

## Adım 8: Docker Image'ı Build Edin

```bash
docker compose -f docker-compose.prod.yml build
```

## Adım 9: Nginx Konfigürasyonu

```bash
# Nginx config dosyasını kopyalayın
cp nginx/somiverse-backend.conf /etc/nginx/sites-available/somiverse-backend.conf

# Domain adınızı düzenleyin
nano /etc/nginx/sites-available/somiverse-backend.conf
# api.yourdomain.com yerine kendi domain'inizi yazın

# Symlink oluşturun
ln -s /etc/nginx/sites-available/somiverse-backend.conf /etc/nginx/sites-enabled/

# Test edin
nginx -t
```

## Adım 10: SSL Sertifikası Alın

```bash
# Certbot ile SSL sertifikası alın
certbot --nginx -d api.yourdomain.com

# Otomatik yenileme test edin
certbot renew --dry-run
```

**Not:** SSL sertifikası almak için domain'inizin DNS kayıtlarının doğru yapılandırılmış olması gerekir.

## Adım 11: Backend'i Başlatın

```bash
# Production docker-compose ile başlatın
docker compose -f docker-compose.prod.yml up -d

# Logları kontrol edin
docker compose -f docker-compose.prod.yml logs -f
```

## Adım 12: Nginx'i Yeniden Başlatın

```bash
systemctl restart nginx
systemctl status nginx
```

## Adım 13: Test Edin

```bash
# Health check
curl https://api.yourdomain.com/api/health

# Tarayıcıdan test edin
# https://api.yourdomain.com/api/health
```

## Yönetim Komutları

### Backend Logları
```bash
docker compose -f docker-compose.prod.yml logs -f backend
```

### Backend'i Durdurma
```bash
docker compose -f docker-compose.prod.yml down
```

### Backend'i Yeniden Başlatma
```bash
docker compose -f docker-compose.prod.yml restart
```

### Backend'i Güncelleme
```bash
cd /opt/somiverse-backend  # veya proje dizininiz
git pull  # veya yeni dosyaları yükleyin
docker compose -f docker-compose.prod.yml build
docker compose -f docker-compose.prod.yml up -d
```

### Nginx Logları
```bash
tail -f /var/log/nginx/somiverse-backend-access.log
tail -f /var/log/nginx/somiverse-backend-error.log
```

## Firewall Ayarları

```bash
# UFW firewall kurulumu
apt install ufw -y

# Gerekli portları açın
ufw allow 22/tcp    # SSH
ufw allow 80/tcp    # HTTP
ufw allow 443/tcp   # HTTPS

# Firewall'u aktif edin
ufw enable
ufw status
```

## Sorun Giderme

### Backend çalışmıyor
```bash
# Container durumunu kontrol edin
docker ps -a

# Logları inceleyin
docker compose -f docker-compose.prod.yml logs backend
```

### Nginx hata veriyor
```bash
# Nginx konfigürasyonunu test edin
nginx -t

# Nginx loglarını kontrol edin
tail -f /var/log/nginx/error.log
```

### SSL sertifikası sorunları
```bash
# Sertifika durumunu kontrol edin
certbot certificates

# Sertifikayı yenileyin
certbot renew
```

## Güvenlik Notları

1. `.env` dosyasını asla Git'e commit etmeyin
2. Firewall'u aktif tutun
3. Düzenli olarak sistem güncellemeleri yapın
4. SSL sertifikalarının otomatik yenilenmesini kontrol edin
5. Backend sadece localhost'ta dinliyor (Nginx üzerinden erişim)

## Monitoring (Opsiyonel)

Backend'in durumunu izlemek için:
- Health check endpoint: `https://api.yourdomain.com/api/health`
- Docker stats: `docker stats somiverse-backend`
- System resources: `htop` veya `top`
