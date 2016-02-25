#Web Servers
[Nginx](#install-nginx)

[Apache](#install-apache)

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