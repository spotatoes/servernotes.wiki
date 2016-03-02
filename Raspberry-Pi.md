#Installing Raspberry Pi Projects

- [Pi-hole](./Raspberry-Pi#install-pi-hole)
- [Kodi](./Raspberry-Pi#install-kodi)

---
##Install Pi-hole

install Raspbian Lite (Jessie or newer) from <https://downloads.raspberrypi.org/raspbian_lite_latest>

set up Raspberry Pi with a static ip on local network

ssh into Raspberry Pi with it's static ip address using `pi` & `raspberry`

install Pi-hole with bash script

    curl -L install.pi-hole.net | bash

configure devices to use the static ip as their primary DNS server

run namebench <https://code.google.com/p/namebench/>

open `/etc/dnsmasq.conf` and uncomment/change following lines

    domain-needed
    bogus-priv
    no-resolv
    server=208.67.222.222
    server=208.67.220.220
    interface=eth0
    listen-address=127.0.0.1
    cache-size=10000
    log-queries

---

##Install Kodi

install Raspbian Lite (Jessie or newer) from https://downloads.raspberrypi.org/raspbian_lite_latest

<http://kodi.wiki/view/HOW-TO:Install_Kodi_on_Raspberry_Pi>
<http://michael.gorven.za.net/>