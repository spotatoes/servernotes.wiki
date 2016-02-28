#Install Basics
add missing public keys - *not sure why*

    sudo apt-key adv --recv-keys --keyserver keyserver.ubuntu.com xxx

install [dialog](http://invisible-island.net/dialog/dialog.html) - an alternative to `whiptail`

    sudo apt-get install dialog

    sudo apt-get install apt-utils

install [nano](http://www.nano-editor.org/) - text editor

    sudo apt-get install nano

install [UnZip](http://www.info-zip.org/UnZip.html) - compression utility

    sudo apt-get install unzip
    sudo apt-get install curl
    sudo apt-get install cron

install [git](http://git-scm.com/) - version control system

    sudo apt-get install git

*useful for python/pip stuff?*

    sudo apt-get --reinstall install bsdutils

install software-properties-common to use any `ppa` on `ubuntu-minimal`

    sudo apt-get install software-properties-common

---

list of packages included in `ubuntu-minimal`

<http://packages.ubuntu.com/trusty/ubuntu-minimal>