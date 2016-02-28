#First Steps

- [Working with packages](./First-Steps#working-with-packages)
- [Working with users](./First-Steps#working-with-users)
- [Working with directories](./First-Steps#working-with-directories)

---

##Working with packages

    apt-get update
    apt-get upgrade
    apt-get dist-upgrade
    apt-get autoremove
    apt-get remove packagename
    apt-get purge packagename

---

##Working with users

install `sudo` to allow noral users to use root commands

    apt-get install sudo

add a user called `gabriel`

    adduser gabriel

not sure about this `adduser gabriel www-data`

    useradd -g www-data gabriel

add user `gabriel` to group `sudo`

    sudo adduser gabriel sudo

disable `sudo` timeout, so only have to provide password once per session

    sudo visudo

add string below to end of final `Defaults` line and save

    ,timestamp_timeout=X

<https://help.ubuntu.com/community/RootSudoTimeout>

---

##Working with directories

remove directory `/var/www/freshrss` and all contents (i.e. recursively)

    sudo rm -rf /var/www/freshrss

copy directory and all contents (i.e. recursively)

    cp -a fullpathoforigin fullpathordestination

symlink file

    ln -s "fullpathoforigin" "fullpathofdestination"

---

#nodejs
curl -sL https://deb.nodesource.com/setup | sudo bash -
apt-get install nodejs
apt-get install build-essential
apt-ge??????
#git
apt-get install git

---------------------------------------------

#python and pip
#stop python
Ctrl+C

#pip
wget https://bootstrap.pypa.io/get-pip.py
python3 get-pip.py

----------------------------------------------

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