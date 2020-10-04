# First Steps

- [Working with packages](./First-Steps#working-with-packages)
- [Working with users](./First-Steps#working-with-users)
- [Working with directories](./First-Steps#working-with-directories)
- [Working with databases](./First-Steps#working-with-databases)
- [Working with OS](./First-Steps#working-with-OS)

---

## Working with packages

    sudo apt-get update
    sudo apt-get upgrade
    sudo apt-get dist-upgrade
    sudo apt-get autoremove
    sudo apt-get remove packagename
    sudo apt-get purge packagename

---

## Working with users

install `sudo` to allow normal users to use root commands

    apt-get install sudo

add a user called `gabriel`

    adduser gabriel

{ not sure about this `adduser gabriel www-data`

    useradd -g www-data gabriel
}

add user `gabriel` to group `sudo`

    sudo adduser gabriel sudo

disable `sudo` timeout, so only have to provide password once per session

    sudo visudo

append string below to end of final `Defaults` line and save

    ,timestamp_timeout=-1

<https://help.ubuntu.com/community/RootSudoTimeout>

---

## Working with directories

create directory

    mkdir dirname

remove directory `/var/www/freshrss` and all contents (i.e. recursively)

    sudo rm -rf /var/www/freshrss

copy directory and all contents (i.e. recursively)

    sudo cp -a fullpathoforigin fullpathordestination

symlink file

    sudo ln -s "fullpathoforigin" "fullpathofdestination"

---

# Working with Databases

open MySQL as `root` user

    sudo mysql -u root -p

list all databases

    SHOW DATABASES;

work on `everything` database

    USE everything;

delete `stuff` table from database

    DROP TABLE stuff;

exit MySQL

    exit

---

# Working with OS

check version of Ubuntu

    lsb_release -a