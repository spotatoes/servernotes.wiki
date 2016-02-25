#Web Servers
- [Nginx](#install-nginx)
- [Apache](#install-apache)

---

##Install Nginx
add the official ppa

    add-apt-repository ppa:nginx/stable

(or use `add-apt-repository ppa:nginx/development` for dev builds)

install nginx

    apt-get update
    apt-get install nginx

###Install fpm (optional)
install php-fpm

    apt-get install php5-fpm

fix security issue in default fpm installation

    nano /etc/php5/fpm/php.ini

uncomment and change 1 to 0 here

    cgi.fix_pathinfo=0

restart fpm

    service php5-fpm restart

---

##Install Apache

    apt-get install apache2

enable rewrite module

    a2enmod rewrite
    sudo service apache2 restart

set `ServerName` in config

    sudo nano /etc/apache2/sites-available/000-default.conf

uncomment `ServerName` and replace default with top level domain name

###Instal PHP (optional)

install PHP (php5)

    sudo apt-get install php5


    sudo apt-get install libapache2-mod-php5 php5-mcrypt php5-cli

install useful php extensions

    sudo apt-get install php5-curl
    sudo apt-get install php5-tidy

*edit config ??*(optional)

    nano /etc/apache2/mods-enabled/dir.conf

reload apache

    service apache2 reload
