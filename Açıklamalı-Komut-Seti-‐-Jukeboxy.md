Elbette, aşağıda belirtilen adımları içeren bir komut seti hazırladım. Bu komut setini Amazon Linux sunucusunda kullanabilirsiniz. Bu örnek komut seti, Laravel projesini kurmak için temel adımları içermektedir. Ancak, özel ihtiyaçlarınıza göre düzenlemeler yapmanız gerekebilir.

**1. Laravel için Sunucu Gereklilikleri:**
```bash
# Gerekli paketleri yükleyin
sudo yum update
sudo yum install -y httpd
sudo yum install -y php php-cli php-mbstring unzip

# Composer'ı indirin ve yükleyin
sudo php -r "copy('https://getcomposer.org/installer', 'composer-setup.php');"
sudo php composer-setup.php --install-dir=/usr/local/bin --filename=composer
sudo rm composer-setup.php

# Laravel projesi için gereken ek PHP modüllerini yükleyin
sudo yum install -y php-xml php-json php-mysqlnd
```

**2. Laravel Projesi Kurulumu:**
```bash
# Proje dosyalarını sunucuya yükleyin (bu örnekte jukeboxy-final.tgz olarak varsayılmıştır)
scp /path/to/jukeboxy-final.tgz ec2-user@your_server_ip:/var/www/html

# Proje dosyalarını çıkartın
cd /var/www/html
sudo tar -xzvf jukeboxy-final.tgz

# Laravel bağımlılıklarını yükleyin
cd /var/www/html/jukeboxy
composer install

# .env dosyasını oluşturun ve gerekli bilgileri ekleyin
cp .env.example .env
nano .env
# (DB_CONNECTION=mysql, DB_HOST=127.0.0.1, DB_PORT=3306, DB_DATABASE=jbwp, DB_USERNAME=root, DB_PASSWORD=d557486b01ba443e8a1d1b3289bf7b97)

# Uygulama anahtarını oluşturun
php artisan key:generate
```

**3. Veritabanı Ayarları:**
```bash
# Veritabanını oluşturun (MySql'e bağlı olduğunuzdan emin olun)
mysql -u root -p
# (şifre: d557486b01ba443e8a1d1b3289bf7b97)
CREATE DATABASE jbwp;
exit

# Veritabanı tablolarını oluşturun
php artisan migrate

# Veritabanı örnek verilerini ekleyin
php artisan db:seed
```

**4. Alan Adı Konfigürasyon Dosyasını Ayarlama:**
```bash
# Apache'yi yeniden başlatın
sudo systemctl restart httpd

# Apache'yi başlangıçta çalışacak şekilde yapılandırın
sudo systemctl enable httpd

# Apache'nin DocumentRoot'unu Laravel projesinin public klasörüne ayarlayın
sudo nano /etc/httpd/conf/httpd.conf
# (DocumentRoot /var/www/html/jukeboxy/public)

# VirtualHost ekleyin
sudo nano /etc/httpd/conf.d/jukeboxy.conf
# (<VirtualHost *:80>
#    ServerAdmin webmaster@your_domain.com
#    DocumentRoot /var/www/html/jukeboxy/public
#    ServerName your_domain.com
#    ErrorLog logs/your_domain.com-error_log
#    CustomLog logs/your_domain.com-access_log common
# </VirtualHost>)

# Apache'yi yeniden başlatın
sudo systemctl restart httpd
```

Bu komut seti, genel bir rehber niteliğindedir ve spesifik ihtiyaçlarınıza göre uyarlamalar yapmanız gerekebilir. Örneğin, veritabanı kullanıcı adı, şifresi ve diğer konfigürasyon ayarları gibi. Ayrıca, güvenlik önlemleri almayı ve üretim ortamında gerekli optimizasyonları yapmayı unutmayın.