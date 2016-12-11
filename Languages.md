#Languages
- [PHP](#install-php)
    - [Extensions](#install-extensions)
    - [Composer](#install-composer)
- [Python](#install-python)

---
##Install PHP

[PHP](http://php.net/) 7 is now the default version in Ubuntu 16.04

    sudo apt-get install php

...however, for redunancy:

    sudo apt-get install php7.0 libapache2-mod-php7.0

to install [PHP](http://php.net/) 5 on older versions

    sudo apt-get install php5

test by creating a new file called `info.php` in the web root

    sudo nano /var/www/html/info.php

```php
<?php
    phpinfo( );
?>
```

###Install extensions

different versions of PHP require corresponing extension versions

- PHP7 - `php7.0-extension`
- PHP5 - `php5-extension`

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

##Install Python

Python 3 should already be installed on Ubuntu 14.04 or above

###install pip

download installer

    wget https://bootstrap.pypa.io/get-pip.py

run pip installer

    python3 get-pip.py

###stop python script while running

    Ctrl+C

###virtual environments

<https://packaging.python.org/en/latest/installing/#creating-and-using-virtual-environments>