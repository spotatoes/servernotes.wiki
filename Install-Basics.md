##Install Basics

install [dialog](http://invisible-island.net/dialog/dialog.html) - an alternative to `whiptail`

    sudo apt-get install dialog

install [nano](http://www.nano-editor.org/) - text editor

    sudo apt-get install nano

install [UnZip](http://www.info-zip.org/UnZip.html) - compression utility

    sudo apt-get install unzip

install [cURL](https://curl.haxx.se/) - transfer data with URL syntax

    sudo apt-get install curl

install [cron](http://ftp.isc.org/isc/cron/) - process scheduling daemon

    sudo apt-get install cron

install [git](http://git-scm.com/) - version control system

    sudo apt-get install git

install software-properties-common to use any `ppa` on `ubuntu-minimal`

    sudo apt-get install software-properties-common

####tldr;

```
    sudo apt-get install -y dialog nano unzip curl cron git software-properties-common
```

##Not important/required?

apt-utils - already included in `ubuntu-minimal`?

    sudo apt-get install apt-utils

bsdutils - already included in `ubuntu-minimal` - *useful for python/pip stuff?*

    sudo apt-get --reinstall install bsdutils

add missing public keys - *not sure why*

    sudo apt-key adv --recv-keys --keyserver keyserver.ubuntu.com xxx

---

##Reference

list of packages included in `ubuntu-minimal`

<http://packages.ubuntu.com/trusty/ubuntu-minimal>