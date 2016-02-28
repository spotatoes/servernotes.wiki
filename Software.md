#Installing Software

- [Let's Encrypt](./Software#install-lets-encrypt)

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