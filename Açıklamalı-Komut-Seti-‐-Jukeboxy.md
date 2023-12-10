Bu komut seti, Laravel projenizi Amazon Linux sunucunuzda ayağa kaldırmanız için adım adım talimatlar içermektedir. Bu komut seti, verilen detaylar ve gereksinimler doğrultusunda oluşturulmuştur. Lütfen detayları projenize uygun olarak güncelleyin.

**1. Sunucu Gereksinimleri:**

```
# Apache ve PHP kurulumu
sudo yum install httpd
sudo amazon-linux-extras install php7.4

# PHP genel modülleri yükleme
sudo yum install php-json php-mbstring php-xml

# Composer kurulumu
php -r "copy('https://getcomposer.org/installer', 'composer-setup.php');"
php composer-setup.php
php -r "unlink('composer-setup.php');"
sudo mv composer.phar /usr/local/bin/composer
```

**2. Laravel Projesi Kurulumu:**

```
# Projeyi sunucuya yükleme
scp /local/path/to/jukeboxy-final.tgz ec2-user@<sunucu_ip_adresi>:/remote/path

# Sunucuda projeyi çıkartma
tar -xzf /remote/path/jukeboxy-final.tgz -C /var/www/html/

# Laravel bağımlılıklarını yükleme
cd /var/www/html/jukeboxy
composer install

# Ortam dosyasını kopyalama ve düzenleme
cp .env.example .env
nano .env  # MySQL bilgilerini ve diğer ayarları güncelle

# Uygulama anahtarını oluştur
php artisan key:generate
```

**3. Veritabanı Ayarları:**

```
# MySql'e giriş yapma
mysql -u root -p

# Veritabanı oluşturma
CREATE DATABASE jbwp;

# Veritabanı dosyasını içe aktarma
mysql -u root -p jbwp < /local/path/to/jukeboxy.sql
```

**4. Alan Adı Konfigürasyonu:**

```
# Apache sanal anahtar dosyasını düzenleme
sudo nano /etc/httpd/conf.d/jukeboxy.conf

# Dosya içeriği
<VirtualHost *:80>
    ServerAdmin webmaster@jukeboxy.com
    DocumentRoot /var/www/html/jukeboxy/public
    ServerName jukeboxy.com

    <Directory /var/www/html/jukeboxy>
        AllowOverride All
    </Directory>

    ErrorLog /var/log/httpd/jukeboxy-error.log
    CustomLog /var/log/httpd/jukeboxy-access.log combined
</VirtualHost>

# Apache'yi yeniden başlatma
sudo systemctl restart httpd
```

Bu adımları uyguladıktan sonra, Laravel proje dosyanız başarıyla sunucunuzda çalışmalıdır. Not: Güvenlik ve performans açısından, gerçek bir ortamda kullanmadan önce dikkatlice incelemeniz ve gerekirse ayarlamalar yapmanız önemlidir.