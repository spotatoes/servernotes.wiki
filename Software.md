#Installing Software

- [Let's Encrypt](./Software#install-lets-encrypt)
- [Node.js](./Software#install-nodejs)
- [Python](./Software#install-python)

---

##Install Let's Encrypt

install pyopenssl with pip _(don't know why)_

    pip install pyopenssl ndg-httpsclient pyasn1

<https://www.digitalocean.com/community/tutorials/how-to-create-a-ssl-certificate-on-apache-for-ubuntu-12-04>

install Let's Encrypt client

    cd /etc

    git clone https://github.com/letsencrypt/letsencrypt

    cd letsencrypt

create `gabrielcli.ini` in `/etc/letsencrypt`

add `ServerName` in `/etc/apache2/sites-available/000-default.conf`

ensure all domains in `/etc/letsencrypt/gabrielcli.ini` have an Apache VirtualHost file

    ./letsencrypt-auto -c gabrielcli.ini

---

##Install Node.js

install Node.js 5 using bash script

    curl -sL https://deb.nodesource.com/setup_5.x | sudo -E bash -
    sudo apt-get install -y nodejs

install npm - Node.js package manager

    sudo apt-get install npm

install build tools (for compiling and installing native add-ons from npm)

    sudo apt-get install -y build-essential

_instructions for installing npm???_

---

##Install Python

###install pip

download installer

    wget https://bootstrap.pypa.io/get-pip.py

run pip installer

    python3 get-pip.py

###stop python script while running

    Ctrl+C

###virtual environments

<https://packaging.python.org/en/latest/installing/#creating-and-using-virtual-environments>