#Install Basics
add missing public keys - *not sure why*

    apt-key adv --recv-keys --keyserver keyserver.ubuntu.com xxx

install useful utilities

    apt-get install dialog (or whiptail)
    apt-get install apt-utils

upgrade packages

    apt-get upgrade

install various utilities

    apt-get install nano
    apt-get install curl
    apt-get install cron
    apt-get install unzip
    apt-get install git

*useful for python/pip stuff?*

    apt-get --reinstall install bsdutils

to use any ppa on minimal ubuntu

    apt-get install software-properties-common