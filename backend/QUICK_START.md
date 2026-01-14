# VPS Deployment - Hızlı Başlangıç

## Ön Hazırlık

1. **DNS Ayarları**: Domain'iniz için A record ekleyin
   ```
   api.yourdomain.com -> VPS_IP_ADDRESS
   ```

2. **VPS Gereksinimleri**:
   - Ubuntu 20.04+ veya Debian 11+
   - Minimum 1GB RAM, 1 CPU
   - Root veya sudo erişimi

## Hızlı Kurulum (5 Dakika)

```bash
# 1. VPS'ye bağlan
ssh root@your-vps-ip

# 2. Docker kur
curl -fsSL https://get.docker.com -o get-docker.sh && sh get-docker.sh
apt install docker-compose-plugin nginx certbot python3-certbot-nginx -y

# 3. Projeyi yükle (Git ile)
cd /opt
git clone <your-repo-url> SomiVerseApp
cd SomiVerseApp/backend

# 4. Environment variables ayarla
cp env.example .env
nano .env  # SUPABASE_URL ve SUPABASE_ANON_KEY değerlerini gir

# 5. Nginx config'i ayarla
cp nginx/somiverse-backend.conf /etc/nginx/sites-available/somiverse-backend.conf
nano /etc/nginx/sites-available/somiverse-backend.conf  # Domain adını değiştir
ln -s /etc/nginx/sites-available/somiverse-backend.conf /etc/nginx/sites-enabled/

# 6. SSL sertifikası al
certbot --nginx -d api.yourdomain.com

# 7. Backend'i başlat
docker compose -f docker-compose.prod.yml up -d

# 8. Test et
curl https://api.yourdomain.com/api/health
```

## Otomatik Deploy Script

```bash
# Deploy script'ini çalıştır
./deploy.sh
```

## Önemli Notlar

- Backend sadece `localhost:4000`'de çalışır (güvenlik için)
- Nginx reverse proxy olarak 443 portunu dinler
- SSL sertifikası otomatik yenilenir (certbot)
- Loglar: `docker compose -f docker-compose.prod.yml logs -f`

Detaylı bilgi için `DEPLOYMENT.md` dosyasına bakın.
