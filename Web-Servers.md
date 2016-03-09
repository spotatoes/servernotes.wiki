#Web Servers
- [Apache](#install-apache)
    - [First Steps](#first-steps)
    - [PHP](#install-php)
    - [Composer](#install-composer)
- [Nginx](#install-nginx)

---

##Install [Apache](http://httpd.apache.org/)

    sudo apt-get install apache2

enable rewrite module

    sudo a2enmod rewrite
    sudo service apache2 restart

set `ServerName` in config, where `fqdn` in your fully qualified domain name (e.g. `www.gripnik.com.conf`)

    sudo nano /etc/apache2/conf-available/fqdn.conf

add following line to the new blank .conf file and save (e.g. `ServerName www.gripnik.com`)

    ServerName fqdn

load new configuration in Apache (e.g. `sudo a2enconf www.gripnik.com`)

    sudo a2enconf fqdn
    sudo service apache2 restart

(Old Method) `sudo nano /etc/apache2/sites-available/000-default.conf` uncomment `ServerName` and replace default with top level domain name

###First Steps

disable bots from crawling server

    sudo nano /var/www/html/robots.txt

add following line and save

    User-agent: * Disallow: /

###Instal PHP

install [PHP](http://php.net/) (php5)

    sudo apt-get install php5

(already installed if apache is installed first `sudo apt-get install libapache2-mod-php5`)

    sudo apt-get install php5-mcrypt
    sudo apt-get install php5-cli

install useful PHP (php5) extensions

    sudo apt-get install php5-curl
    sudo apt-get install php5-tidy

*edit config ??*(optional)

    sudo nano /etc/apache2/mods-enabled/dir.conf

reload Apache

    service apache2 reload

###Install Composer

this is the official method, however it does not work <https://getcomposer.org/download/>

    sudo php -r "readfile('https://getcomposer.org/installer');" > composer-setup.php
    sudo php -r "if (hash('SHA384', file_get_contents('composer-setup.php')) === '41e71d86b40f28e771d4bb662b997f79625196afcca95a5abf44391188c695c6c1456e16154c75a211d238cc3bc5cb47') { echo 'Installer verified'; } else { echo 'Installer corrupt'; unlink('composer-setup.php'); }"
    sudo php composer-setup.php
    sudo php -r "unlink('composer-setup.php');"

this works, but not as secure as above (installing system wide)

    sudo curl -sS https://getcomposer.org/installer | sudo php -- --install-dir=/usr/local/bin --filename=composer

---

##Install nginx
add the official ppa

    add-apt-repository ppa:nginx/stable

-OR- use `add-apt-repository ppa:nginx/development` for dev builds

install [nginx](http://nginx.org/)

    apt-get update
    apt-get install nginx

###Install FastCGI Process Manager for PHP (optional)
install php-fpm

    apt-get install php5-fpm

fix security issue in default fpm installation

    nano /etc/php5/fpm/php.ini

uncomment and change 1 to 0 here

    cgi.fix_pathinfo=0

restart fpm

    service php5-fpm restart