# Installing Software

- [Glances](./Software#glances)
- [Jekyll](./Software#jekyll)
- [Let's Encrypt](./Software#install-lets-encrypt)
- [Node.js](./Software#install-nodejs)

---

## Install Glances

```
sudo apt-get install python-pip
sudo apt-get install python-dev
sudo pip install bottle
sudo apt-get install lm-sensors hddtemp
sudo pip install Glances
glances -w
```

To quit
`Ctrl+C`

---

## Install Jekyll

install `ruby` and `ruby-dev` using Brightbox `ppa` - check for newest version [here](https://www.brightbox.com/docs/ruby/ubuntu/)

    sudo apt-add-repository ppa:brightbox/ruby-ng
    sudo apt-get update
    sudo apt-get install ruby2.3
    sudo apt-get install ruby2.3-dev

install `make` - not necessary on new versions of Ubuntu

    sudo apt-get install make

install RubyGems - check for newest version [here](https://rubygems.org/pages/download)

    sudo wget https://rubygems.org/rubygems/rubygems-2.6.6.zip
    sudo unzip rubygems-2.6.6.zip
    cd rubygems-2.6.6
    sudo ruby setup.rb

update gems

    sudo gem update
    sudo gem clean

install `bundler`

    sudo gem install bundler

install libffi - for Ubuntu 15 and above at least

    sudo apt-get install ruby-ffi

install Jekyll

    sudo gem install jekyll

use Jekyll - docs at [jekyllrb.com](https://jekyllrb.com/)

---

## Install Let's Encrypt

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

## Install Node.js

install Node.js 5 using bash script

    curl -sL https://deb.nodesource.com/setup_5.x | sudo -E bash -
    sudo apt-get install -y nodejs

This is possible no longer relevant, but found a reference to installing a PPA:
```
sudo add-apt-repository ppa:chris-lea/node.js
```

install npm - Node.js package manager

    sudo apt-get install npm

install build tools (for compiling and installing native add-ons from npm)

    sudo apt-get install -y build-essential

_instructions for installing npm???_