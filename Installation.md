### Pakete installieren:

`sudo apt-get install apache2 libapache2-mod-php7.0 php7.0 php-imagick php7.0-mysql php7.0-curl php7.0-mbstring php7.0-dom  mysql-server git tesseract-ocr tesseract-ocr-deu imagemagick poppler-utils composer zip unzip`

### Composer Asset Plugin Installieren

`[sudo] composer global require "fxp/composer-asset-plugin:^1.2.0"`

### zum HTML Root verzeichnis gehen

`cd /var/www/html`

### Repo clonen

`sudo git clone --branch "0.1.1" https://github.com/ToSchQLB/letter-safe.git ./letter-safe/`

_für Weiterentwicklung:_

`sudo git clone https://github.com/ToSchQLB/letter-safe.git ./letter-safe/`

### Composer Repos installieren

`sudo chown -R www-data:www-data letter-safe`

`cd letter-safe`

`[sudo] composer install --no-dev`

_für Weiterentwicklung:_

`sudo composer install`

### Datenbank anlegen

`echo "create database lettersafe" | sudo mysql -u <DB-USER> -p`

### Datenbank konfigurieren

`sudo nano config/db.php`

### Datenbank erstellen

`php yii migrate`

### Verarbeitung via cronjob

`sudo crontab -e`

_folgende Zeile am Ende einfügen:_

`* * * * * php /var/www/html/letter-safe/yii queue/execute > /dev/null 2>&1 &`