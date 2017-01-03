### Pakete installieren:

`sudo apt-get install apache2 libapache2-mod-php7.0 php7.0 php-imagick php7.0-mysql php7.0-curl php7.0-mbstring php7.0-dom  mysql-server git tesseract-ocr tesseract-ocr-deu imagemagick poppler-utils composer`

### Composer Asset Plugin Installieren

`composer global require "fxp/composer-asset-plugin:^1.2.0"`

### zum HTML Root verzeichnis gehen

`cd /var/www/html`

### Repo clonen

`sudo git clone https://github.com/ToSchQLB/letter-safe.git ./letter-safe/`

### Composer Repos installieren

`cd letter-safe`

`sudo composer install`

`sudo chown -R www-data:www-data letter-safe`1. 

### Datenbank anlegen

`echo "create database lettersafe" | sudo mysql -u <DB-USER> -p`

### Datenbank konfigurieren

`sudo wget http://toschqlb.alfahosting.org/letter-safe/config.zip`

`sudo unzip config.zip`

`sudo unlink config.zip`

`sudo nano config/db.php`

### Datenbank erstellen

`sudo wget http://toschqlb.alfahosting.org/letter-safe/yii`

`sudo mkdir runtime`

`sudo mkdir runtime/logs`

`sudo mkdir runtime/cache`

`sudo mkdir web/assets`

`sudo mkdir vendor/bower`

`sudo mkdir vendor/bower/jquery`

`sudo mkdir vendor/bower/jquery/dist`

`sudo mkdir vendor/bower/bootstrap`

`sudo mkdir vendor/bower/bootstrap/dist`

`php yii migrate`