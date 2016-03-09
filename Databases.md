#Install Databases
- [MySQL](#install-mysql)
- [MariaDB](#install-mariadb)
- [SQLite](#install-sqlite)

---

##Install MySQL

install MySQL package

    apt-get install mysql-server

install MySQL plugin for PHP (optional)

    apt-get install php5-mysql

setup MySQL

    mysql_install_db
    mysql_secure_installation

###Useful commands

change MySQL password when logged in
 
    SET PASSWORD = PASSWORD('newpassword');

to exit MySQL shell

    exit

---

##Install MariaDB

visit <https://downloads.mariadb.org/mariadb/repositories/> and follow instructions

OR use these defaults for Ubuntu 14.04 (Trusty), MariaDB 10.1 and a London download mirror

    sudo apt-get install software-properties-common
    sudo apt-key adv --recv-keys --keyserver hkp://keyserver.ubuntu.com:80 0xcbcb082a1bb943db
    sudo add-apt-repository 'deb [arch=amd64,i386] http://lon1.mirrors.digitalocean.com/mariadb/repo/10.1/ubuntu trusty main'

update repositories

    sudo apt-get update

install MariaDB package

    sudo apt-get install mariadb-server

login to MariaDB shell (as `root` user and prompt for password)

    sudo mysql -u root -p

exit MariaDB shell

    \q

to change a user's password from standard linux shell

    sudo mysqladmin -u 'gabriel' -p 'old-password' password 'new-password'

---

##Install SQLite

SQLite 3 should already be installed (not in ubuntu minimal), first check with

    sqlite3

if it is not installed, install the package

    sudo apt-get install sqlite3

install development package - useful for running apps with Ruby, etc (optional)

    sudo apt-get install libsqlite3-dev