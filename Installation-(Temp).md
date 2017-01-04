### Pakete installieren:

`sudo apt-get install apache2 libapache2-mod-php7.0 php7.0 php-imagick php7.0-mysql php7.0-curl php7.0-mbstring php7.0-dom  mysql-server git tesseract-ocr tesseract-ocr-deu imagemagick poppler-utils composer`

### Composer Asset Plugin Installieren

`composer global require "fxp/composer-asset-plugin:^1.2.0"`

### zum HTML Root verzeichnis gehen

`cd /var/www/html`

### Projekt laden

`sudo mkdir letter-safe`

`cd letter-safe`

`sudo wget http://toschqlb.alfahosting.org/letter-safe/letter-safe.zip`

`sudo unzip letter-safe.zip`

`sudo unlink letter-safe.zip`

### Datenbank anlegen

`echo "create database lettersafe" | sudo mysql -u <DB-USER> -p`

### Datenbank konfigurieren

`sudo wget http://toschqlb.alfahosting.org/letter-safe/config.zip`

`sudo nano config/db.php`

`cd ..`

`sudo chown -R www-data:www-data letter-safe` 

### Datenbank erstellen

`php letter-safe/yii migrate`