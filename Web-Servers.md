# Web Servers
- [Apache](#install-apache)
    - [First Steps](#first-steps)
- [Nginx](#install-nginx)
    - [php-fpm](#install-fastcgi-process-manager-for-php)

---

## Install [Apache](http://httpd.apache.org/)

    sudo apt-get install apache2

enable rewrite module

    sudo a2enmod rewrite
    sudo service apache2 restart

set `ServerName` in config

    sudo nano /etc/apache2/conf-available/www.example.com.conf

add following line to the new blank `www.exmple.com.conf` file and save

    ServerName www.example.com

load new configuration in Apache

```bash
sudo a2enconf www.example.com
sudo service apache2 restart
```

(Old Method) `sudo nano /etc/apache2/sites-available/000-default.conf` uncomment `ServerName` and replace default with top level domain name

### First Steps

disable bots from crawling server

    sudo nano /var/www/html/robots.txt

add following line and save

    User-agent: * Disallow: /

### Example .conf
```apache
<Virtualhost *:80>
  ServerName rss.gripnik.com
  ServerAlias rss.gripnik.com
  DocumentRoot /var/www/freshrss

   <Directory "/var/www/freshrss">
        RewriteEngine On
        Options +FollowSymLinks +Indexes
        AllowOverride All
    </Directory>

RewriteEngine on
RewriteRule ^ https://%{SERVER_NAME}%{REQUEST_URI} [L,QSA,R=permanent]
</Virtualhost>
```

---

## Install nginx
add the official ppa

    add-apt-repository ppa:nginx/stable

-OR- use `add-apt-repository ppa:nginx/development` for dev builds

install [nginx](http://nginx.org/)

    apt-get update
    apt-get install nginx

### Install FastCGI Process Manager for PHP
install php-fpm

    apt-get install php5-fpm

fix security issue in default fpm installation

    nano /etc/php5/fpm/php.ini

uncomment and change 1 to 0 here

    cgi.fix_pathinfo=0

restart fpm

    service php5-fpm restart