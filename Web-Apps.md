#Install Web Apps

- [Adminer](./Web-Apps#install-adminer)
- [Baikal](./Web-Apps#install-baikal)
- [CherryMusic](./Web-Apps#install-cherrymusic)
- [Wallabag](./Web-Apps#install-wallabag)
- [Unmark](./Web-Apps#install-unmark)

---

##Install Adminer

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

##Install Baikal

delete and recreate the empty file called `ENABLE_INSTALL` in the `Specific` folder if necessary

make sure `Specific` is writeable

    chown -R www-data:www-data /var/www/baikal/Specific

---

##Install CherryMusic

navigate to folder containing web root

    cd /var/www/

download latest version with git

    git clone -b master https://github.com/devsnd/cherrymusic.git

_install python3??_

install dependencies

    sudo apt-get install imagemagick php5-imagick vorbis-tools lame flac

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

need to add instructions about setting up VirtualHost and subdomain

---

##Install Wallabag

navigate to web root directory

    cd /var/www/html

download latest version

    wget http://wllbg.org/latest

unzip Wallabag

    unzip latest

rename the extracted directory with `mv`

e.g. `mv wallabag-1.9.1 wallabag`

install Twig for Wallabag

    cd wallabag

download Composer

    curl -s http://getcomposer.org/installer | php

install Composer

    php composer.phar install

let web server write to wallabag

    chown -R www-data:www-data /var/www/html/wallabag

create database called `databasename` as root MySQL user

    mysql -p -u root
    CREATE DATABASE databasename;
    GRANT ALL PRIVILEGES ON `databasename`.* TO 'databaseuser'@'localhost' IDENTIFIED BY 'mypassword';
    exit

navigate to wallabag installation via browser to finish installation

---

##Install Unmark

navigate to folder containing web root

    cd /var/www/

download latest version with git

    git clone -b master https://github.com/plainmade/unmark.git

copy `/application/config/database-sample.php` to `/application/config/database.php`

fill in proper database credentials in `/application/config/database.php`

navigate to unmark installation via browser to finish installation