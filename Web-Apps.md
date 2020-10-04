# Install Web Apps

- [Adminer](./Web-Apps#install-adminer)
- [Ajenti](./Web-Apps#install-ajenti)
- [Baikal](./Web-Apps#install-baikal)
- [CherryMusic](./Web-Apps#install-cherrymusic)
- [FreshRSS](./Web-Apps#install-freshrss)
- [Full-Text RSS](./Web-Apps#install-full-text-rss)
- [Grav](./Web-Apps#install-grav)
- [Lychee](./Web-Apps#install-lychee)
- [Piwik](./Web-Apps#install-piwik)
- [Selfoss](./Web-Apps#install-selfoss)
- [Shaarli](./Web-Apps#install-shaarli)
- [Wallabag](./Web-Apps#install-wallabag)
- [Unmark](./Web-Apps#install-unmark)

---

## Install Adminer

navigate to web root

    cd /var/www/html

download latest file

    wget https://sourceforge.net/projects/adminer/files/latest/download

OR find the php file which only has English language and MySQL database support e.g.
 
    wget http://downloads.sourceforge.net/adminer/adminer-4.2.2-mysql-en.php

find name of adminer file *???*

    ls

navigate to appropriate adminer url in browser

---

## Install Ajenti

add Ajenti repository key to Ubuntu (bash only command)

    wget http://repo.ajenti.org/debian/key -O- | sudo apt-key add -
    echo "deb http://repo.ajenti.org/ng/debian main main ubuntu" | sudo tee -a /etc/apt/sources.list

update repositories

    sudo apt-get update

install Ajenti

    sudo apt-get install ajenti

start(restart) Ajenti

    sudo service ajenti restart

Edit `/etc/ajenti/config.json` to ensure your ip is in host
eg. `"host": "101.101.101.101",`

Change line 84 of `/usr/lib/python2.7/dist-packages/gevent/ssl.py` to `ctx = __ssl__.SSLContext(ssl_version)`

restart Ajenti

    service ajenti restart

visit `https://server.com:8000`

username is `root` & password is `admin`

---

## Install Baikal

delete and recreate the empty file called `ENABLE_INSTALL` in the `Specific` folder if necessary

make sure `Specific` is writeable

    chown -R www-data:www-data /var/www/baikal/Specific

---

## Install CherryMusic

need to update instructions with <http://fomori.org/blog/?p=687>

install dependencies

    sudo apt-get install imagemagick php5-imagick vorbis-tools lame flac

create `cherrymusic` user for running CherryMusic

    adduser cherrymusic

switch to using shell as `cherrymusic` user

    su cherrymusic

navigate to folder containing web root

    cd /var/www/

download latest version with git

    git clone -b master https://github.com/devsnd/cherrymusic.git

setup CherryMusic on a free port

    python3 cherrymusic --setup --port 21402

run CherryMusic

    python3 cherrymusic

run in background (optional)

    (python3 cherrymusic &)

find running background process

    ps ax | grep python3

end running background process

    kill <pid>

run on boot with cron

_(???)_ `crontab cherrymusic`

    nano crontab -e

add line to crontab

    @reboot cd /path/to/your/cherrymusic/installation ; (python3 cherrymusic &)

navigate to appropriate port in browser

!! need to add instructions about setting up VirtualHost and subdomain

(will not work with .wma files on Ubuntu 14 or lower see <http://fomori.org/cherrymusic/Setup%20Guide.html>)

---

## Install FreshRSS

install `php5` module dependencies

(already installed with php5 earlier) `sudo apt-get install php5-curl`

    sudo apt-get install php5-gmp
    sudo apt-get install php5-sqlite
    sudo apt-get install php5-mysql

restart Apache to load new modules

    sudo service apache2 restart

navigate to web root

    cd /var/www/html

download latest version from Github

    sudo wget https://github.com/FreshRSS/FreshRSS/archive/master.zip

extract Freshrss using `unzip`

    sudo unzip master.zip

rename extracted directory `FreshRSS-master` using `mv`

    sudo mv FreshRSS-master freshrss

delete downloaded archive

    sudo rm master.zip

fix permissions using globbing (only for `bash`?)

    sudo chgrp www-data /var/www/html/freshrss/data/{cache,users,favicons,persona,tokens}
    sudo chmod g+w /var/www/html/freshrss/data/{cache,users,favicons,persona,tokens}

??? investigate combining these two commands with the two above

    sudo chgrp www-data /var/www/html/freshrss/data/
    sudo chmod g+w /var/www/html/freshrss/data/

move installation to `/usr/share`

    sudo mv /var/www/html/freshrss /usr/share/freshrss

symlink only the required folder `/p` to the web root

    sudo ln -s /usr/share/freshrss/p /var/www/html/freshrss

schedule updates using `cron`, open `cron` (as user `www-data` for security)

    sudo crontab -u www-data -e

(you may have to choose from a selection of text editors - `nano` is easiest)

add following line and save (runs at 20 minutes past every hour)

    20 * * * * php /usr/share/freshrss/app/actualize_script.php > /tmp/FreshRSS.log 2>&1

---

## Install Full-Text RSS

copy current version to web root

    cd /var/www/html
    sudo mv full-text-rss-3.6 full-text-rss

update to latest version of website configurations

    cd full-text-rss
    sudo wget https://codeload.github.com/fivefilters/ftr-site-config/zip/master
    sudo unzip master
    sudo rm master
[    sudo mv ftr-site-config-master standard    ]
[    sudo mv -f standard site_config/    ]
    sudo rsync -avhR --dry-run /var/www/html/full-text-rss/ftr-site-config-master/ /var/www/html/full-text-rss/site_config/standard/

    sudo rsync -Ravh ftr-site-config-master/*.* site_config/standard/

allow full-text-rss to update site patterns via its internal php system, by making `site_config` folder writeable

    sudo chgrp www-data /var/www/html/full-text-rss/site_config
    sudo chmod g+w /var/www/html/full-text-rss/site_config

schedule updates to site patterns using `cron`, open `cron` (as user `www-data` for security)

    sudo crontab -u www-data -e

(you may have to choose from a selection of text editors - `nano` is easiest)

add following line and save (runs at 3am every second day) ! THIS RUNS A LOCAL CRONJOB, MIGHT NEED TO RUN EXTERNALLY WITH KEY (details at `/full-text-rss/admin/update.php`)

    0 3 */2 * * php /var/www/html/full-text-rss/admin/update.php > /tmp/fulltextrss-sitepatternupdate.log 2>&1

create custom configuration

    sudo cp config.php custom_config.php
    sudo nano custom_config.php

restrict display of native ads

`^W` `native ads`

find relevant section and edit `username` and `password` variables

`^W` `RESTRICT ACCESS`

---

## Install Grav

download and extract a skeleton

run this bash shell script to fix broken permissions

    #!/bin/sh
    chown www-data:www-data .
    chown -R www-data:www-data *
    find . -type f | xargs chmod 664
    find ./bin -type f | xargs chmod 775
    find . -type d | xargs chmod 775
    find . -type d | xargs chmod +s
    umask 0002

-OR-

substitute user with appropriate user from NFS

-OR-

change group owner of grav installation directory to `web`

    chgrp -R web gravinstalldirectory

---

## Install Lychee

---

## Install Piwik

    cd /var/www
    sudo wget http://builds.piwik.org/latest.zip
    sudo unzip latest.zip
    sudo rm latest.zip
    sudo rm How\ to\ install\ Piwik.html
    cd piwik
    c composer.phar install
    sudo curl -sS https://getcomposer.org/installer | sudo php composer.phar install
    

---

## Install Selfoss

Notes found from 2015 - need tidying
```
Install php-sqlite5

---

Make relevant folders 777 writeable

---

Lots of:
sudo service apache2 restart

---

Uncomment:
#RewriteBase /selfoss

---

Add following to in etc/apache2/apache2.conf :
<Directory "<document root>/selfoss" >
AllowOverride All
</Directory>

---

Create file called selfoss in /etc/cron.hourly/ with following:
#!/bin/bash
LOAD=$(unset LANG; uptime | awk '{ print $11 }' | sed 's/,$//' )
if [[ $LOAD < 1 ]]
then   
      /usr/bin/curl -s -S -m 3300 http://127.0.0.1/selfoss/update >/dev/null
fi
exit 0

Then make it executable with:
sudo chmod +x /etc/cron.hourly/selfoss

---

In .htaccess
Replace:
Order deny,allow
Deny from all

with:
Require all denied

---

No trailing forward slash in Wallabag link in config.ini

---

Not necessary:
Add following to selfoss .htaccess file:
Options FollowSymLinks
```

---

## Install Shaarli

navigate to web root directory

    cd /var/www/html

download latest version - 2 options:

    sudo wget $(curl -s https://api.github.com/repos/shaarli/Shaarli/releases/latest | grep 'browser_' | cut -d\" -f4)

or... visit https://github.com/shaarli/Shaarli/releases/latest to find URL, then use it e.g.:

    sudo wget https://github.com/shaarli/Shaarli/archive/v0.7.0.zip

extract Shaarli with unzip

    unzip v0.7.0.zip

rename the extracted directory with `mv`

e.g. `mv v0.7.0 shaarli`

navigate to installation directory

    cd shaarli

let web server write to required directories !! need to check

    sudo chgrp www-data ./{data,cache,pagecache,tmp}/
    sudo chmod -R g+w ./{data,cache,pagecache,tmp}/

navigate to shaarli installation via browser to finish installation

---

## Install Wallabag

navigate to web root directory

    cd /var/www/html

download latest version

    wget http://wllbg.org/latest

extract Wallabag with unzip

    unzip latest

rename the extracted directory with `mv`

e.g. `mv wallabag-1.9.1 wallabag`

> install Twig for Wallabag

>     cd wallabag

> download Composer

>     curl -s http://getcomposer.org/installer | php

> install Composer

>     php composer.phar install

let web server write to wallabag

    chown -R www-data:www-data /var/www/html/wallabag

create database called `databasename` as root MySQL user

    mysql -p -u root
    CREATE DATABASE databasename;
    GRANT ALL PRIVILEGES ON `databasename`.* TO 'databaseuser'@'localhost' IDENTIFIED BY 'mypassword';
    exit

navigate to wallabag installation via browser to finish installation

VERSION 2

Assuming `composer` is installed, navigate to web root directory

cd /var/www/html

download Wallabag with Git

git clone https://github.com/wallabag/wallabag.git

navigate to installation directory

    cd wallabag

download latest version with a Git `checkout`

    git checkout 2.0.8

possibly ignore the first of these !! check

    sudo apt-get install php5-intl

    sudo apt-get install php5-gd && sudo service apache2 restart

install dependencies with `composer`

    sudo SYMFONY_ENV=prod composer install --no-dev -o --prefer-dist

supply database details

database_driver: `pdo_sqlite`
database_host: `localhost`
database_port: ` `
database_name: `wallabag`
database_user: `wallabaguser`
database_password: `wallabagpassword`
database_path: ` `
database_table_prefix: ` `
mailer_transport: ` `
mailer_host: `localhost`
mailer_user: ` `
mailer_password: ` `
locale: `en`
secret: `fdcbe883cb176ba78220bec00f5f2b26`
twofactor_auth: `false`
twofactor_sender: ` `
fosuser_confirmation: `true`
from_email: `wallabag@example.com`

make `.../var/www/html/wallabag/var/cache/prod/annotations` writable !! not like this

    sudo chgrp www-data ./
    sudo chmod -R g+w ./var/cache/prod/annotations/

    sudo chgrp php ./var/cache/prod/annotations/

finish installation

    php bin/console wallabag:install --env=prod

---

## Install Unmark

navigate to folder containing web root

    cd /var/www/

download latest version with git

    git clone -b master https://github.com/plainmade/unmark.git

copy `/application/config/database-sample.php` to `/application/config/database.php`

fill in proper database credentials in `/application/config/database.php`

navigate to unmark installation via browser to finish installation