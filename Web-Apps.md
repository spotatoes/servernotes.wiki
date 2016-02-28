#Install Web Apps

- [Adminer](./Web-Apps#install-adminer)
- [CherryMusic](./Web-Apps#install-cherrymusic)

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


# Install CherryMusic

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