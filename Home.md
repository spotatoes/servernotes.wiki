#first steps

    apt-get update
    apt-get upgrade
    apt-get dist-upgrade
    apt-get autoremove

    apt-get install sudo

    adduser gabriel

/* adduser gabriel www-data

add user to sudo group

    sudo adduser <username> sudo

disable sudo timeout, so only have to provide password once per session

    sudo visudo

add string below to end of final Defaults line and save

    ,timestamp_timeout=X

https://help.ubuntu.com/community/RootSudoTimeout

---

#login with ssh key

- run puttygen.exe with parameters SSH-2 RSA and 2048 bits
- generate a Key passhphrase using KeePass and enter it in (??? use existing user's password???)puttygen
- save public and private keys locally
- add private key to entry in KeePass as Attachment
- add public key to server:
    - first make directory .shh in /home/user

    cd /home/gabriel/.ssh
    sudo nano authorized_keys

- paste the Public key as long text string into nano and save
- ensure all files are not group or world writeable

    chmod go-w $HOME $HOME/.ssh $HOME/.ssh/authorized_keys

- change config

    sudo nano /etc/ssh/sshd_config

- change following values

    RSAAuthentication yes
    PubkeyAuthentication yes
    ChallengeResponseAuthentication no
    PasswordAuthentication no

- reload ssh

    sudo /etc/init.d/ssh reload

-------------------------------------

#add missing public keys
apt-key adv --recv-keys --keyserver keyserver.ubuntu.com xxx

apt-get install dialog (or whiptail)
apt-get install apt-utils
apt-get upgrade

#install various utilities
apt-get install nano
apt-get install curl
apt-get install cron
apt-get install unzip
apt-get install git
apt-get --reinstall install bsdutils

#to use ppa on minimal ubuntu
apt-get install software-properties-common

-----------------------------------------

#install nginx
add-apt-repository ppa:nginx/stable
OR
add-apt-repository ppa:nginx/development
apt-get update
apt-get install nginx

#install php-fpm
apt-get install php5-fpm

#fix security issue
nano /etc/php5/fpm/php.ini
#uncomment and change 1 to 0 here
cgi.fix_pathinfo=0

service php5-fpm restart

-----------------------------------------

#install apache
apt-get install apache2
#enable rewrite module
a2enmod rewrite
sudo service apache2 restart
#set ServerName in conf
sudo nano /etc/apache2/sites-available/000-default.conf
#uncomment ServerName and add top level domain name

#php
sudo apt-get install php5 libapache2-mod-php5 php5-mcrypt php5-cli
sudo apt-get install php5-curl && sudo apt-get install php5-tidy

#optional
nano /etc/apache2/mods-enabled/dir.conf
service apache2 reload

--------------------------------------------

#MySQL
apt-get install mysql-server php5-mysql
mysql_install_db
mysql_secure_installation

#Change MySQL password when logged in
SET PASSWORD = PASSWORD('newpassword');

##exit MySQL shell
exit

---------------------------------------------

#MariaDB - just visit https://downloads.mariadb.org/mariadb/repositories/
apt-key adv --recv-keys --keyserver hkp://keyserver.ubuntu.com:80 0xcbcb082a1bb943db
add-apt-repository 'deb http://lon1.mirrors.digitalocean.com/mariadb/repo/10.1/ubuntu vivid main'
apt-get update

-----------------------------

#sqlite
apt-get install sqlite3 libsqlite3-dev

#adminer
cd /var/www/html
wget http://downloads.sourceforge.net/adminer/adminer-4.2.1-mysql-en.php

#nodejs
curl -sL https://deb.nodesource.com/setup | sudo bash -
apt-get install nodejs
apt-get install build-essential
apt-ge??????
#git
apt-get install git

--------------------------------------

#cherrymusic
cd /var/www/
git clone -b master https://github.com/devsnd/cherrymusic.git
apt-get install imagemagick php5-imagick vorbis-tools lame flac
#setup
python3 cherrymusic --setup --port 21402
#run
python3 cherrymusic
#run in background
(python3 cherrymusic &)
#find background process
ps ax | grep python3
#end background process
kill <pid>
#crontab cherrymusic
nano crontab -e
@reboot cd /path/to/your/cherrymusic/installation ; (python3 cherrymusic &)

---------------------------------------------

#unmark
git clone -b master https://github.com/plainmade/unmark.git
#Copy /application/config/database-sample.php to /application/config/database.php
#Fill in proper database credentials in /application/config/database.php

---------------------------------------------

#python and pip
#stop python
Ctrl+C

#pip
wget https://bootstrap.pypa.io/get-pip.py
python3 get-pip.py

----------------------------------------------

#freshrss
apt-get install php5-curl php5-gmp php5-sqlite php5-mysql
cd /var/www
wget https://github.com/FreshRSS/FreshRSS/archive/master.zip
unzip master.zip
mv FreshRSS-master freshrss
rm master.zip

chgrp www-data /var/www/html/freshrss/data/cache
chmod g+w /var/www/html/freshrss/data/cache
chgrp www-data /var/www/html/freshrss/data/users
chmod g+w /var/www/html/freshrss/data/users
chgrp www-data /var/www/html/freshrss/data/favicons
chmod g+w /var/www/html/freshrss/data/favicons
chgrp www-data /var/www/html/freshrss/data/persona
chmod g+w /var/www/html/freshrss/data/persona
chgrp www-data /var/www/html/freshrss/data
chmod g+w /var/www/html/freshrss/data
chgrp www-data /var/www/html/freshrss/data/tokens
chmod g+w /var/www/html/freshrss/data/tokens

OR

chgrp www-data /var/www/html/freshrss/data/{cache,users,favicons,persona,tokens}
chmod g+w /var/www/html/freshrss/data/{cache,users,favicons,persona,tokens}

mv /var/www/html/freshrss /usr/share/freshrss
ln -s /usr/share/freshrss/p /var/www/html/freshrss/

crontab -u www-data -e
20 * * * * php /var/www/html/freshrss/app/actualize_script.php > /tmp/FreshRSS.log 2>&1

-----------------------------------------------

useradd -g www-data gabriel

---------------------------------------------

#wallabag
cd /var/www/html
wget http://wllbg.org/latest
unzip latest
mv wallabag-??????? wallabag
#install twig for wallabag
cd wallabag
curl -s http://getcomposer.org/installer | php
php composer.phar install
#let web server write to wallabag
chown -R www-data:www-data /var/www/html/wallabag
#create database
mysql -p -u root
CREATE DATABASE databasename;
GRANT ALL PRIVILEGES ON `databasename`.* TO 'databaseuser'@'localhost' IDENTIFIED BY 'mypassword';
exit
#finish installation via browser /wallabag

-----------------------------------------------

#grav
download and extract a skeleton
run this shell script to fix broken permissions:

#!/bin/sh
chown www-data:www-data .
chown -R www-data:www-data *
find . -type f | xargs chmod 664
find ./bin -type f | xargs chmod 775
find . -type d | xargs chmod 775
find . -type d | xargs chmod +s
umask 0002

#or substitute user with appropriate user from NFS, or just:
chgrp -R web gravinstalldirectory

----------------------------------------------------

#remove directory and all contents
rm -rf directoryname
eg sudo rm -rf /var/www/freshrss

#copy directory and all contents
cp -a directoryname

#copy directory and all contents
cp -a fullpathoforigin fullpathordestination

#symlink file
ln -s "fullpathoforigin" "fullpathofdestination"

------------------------------------------------------

#apt-get remove packagename
#apt-get purge packagename
#apt-get autoremove

---------------------------------------------------

#baikal
delete and recreate the empty file called ENABLE_INSTALL in the Specific folder if necessary

#make sure Specific is writeable
chown -R www-data:www-data /var/www/baikal/Specific

--------------------------------------------------------

#lets encrypt

pip install pyopenssl ndg-httpsclient pyasn1

https://www.digitalocean.com/community/tutorials/how-to-create-a-ssl-certificate-on-apache-for-ubuntu-12-04

#lets encrypt2
apt-get install git
cd /etc
git clone https://github.com/letsencrypt/letsencrypt
cd letsencrypt
#create gabrielcli.ini in /etc/letsencrypt
#add ServerName in /etc/apache2/sites-available/000-default.conf
#ensure all domains in gabrielcli.ini have an Apache VirtualHost file
./letsencrypt-auto -c gabrielcli.ini

----------------------------------------------------

#ajenti
wget http://repo.ajenti.org/debian/key -O- | sudo apt-key add -
echo "deb http://repo.ajenti.org/ng/debian main main ubuntu" | sudo tee -a /etc/apt/sources.list
sudo apt-get update && sudo apt-get install ajenti
sudo service ajenti restart

Edit /etc/ajenti/config.json to ensure your ip is in host eg.
"host": "101.101.101.101",

Change line 84 of /usr/lib/python2.7/dist-packages/gevent/ssl.py to ctx = __ssl__.SSLContext(ssl_version)

service ajenti restart

visit https://server.com:8000 use root & admin

----------------------------------------------

#fish
#allow for installing ppa if using ubuntu-minimal
sudo apt-get install python-software-properties

sudo add-apt-repository ppa:fish-shell/nightly-master
sudo apt-get update
sudo apt-get install fish
#change default shell to fish
chsh -s /usr/local/bin/fish
-- or --
chsh -s /usr/bin/fish
#change back
chsh -s /bin/bash

#install fisherman
#install dependencies
apt-get install git
apt-get install make

curl -sL install.fisherman.sh | fish 

----------------------------------------------

#if locale is broken
sudo locale-gen en_US en_US.UTF-8
sudo dpkg-reconfigure locales

---------------------------------------------

Pi-hole
#install raspbian lite (jessie or above)
#set up static ip on local network
#ssh using: pi raspberry
curl -L install.pi-hole.net | bash
#configure devices to use the static ip as their primary DNS server
#run namebench https://code.google.com/p/namebench/
#open /etc/dnsmasq.conf and uncomment/change following lines
domain-needed
bogus-priv
no-resolv
server=208.67.222.222
server=208.67.220.220
interface=eth0
listen-address=127.0.0.1
cache-size=10000
log-queries