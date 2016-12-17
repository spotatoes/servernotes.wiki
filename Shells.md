#Working with shells

- [bash](./Shells#bash)
- [fish](./Shells#install-fish)
    - [fisherman](./Shells#install-fisherman)

---

##Bash
turn on default terminal colours for user from their `home` directory

open `.bashrc` and uncomment `#force_color_prompt=yes`

exit a non-responsive shell

`^C` (Ctrl+C) or `^D` (Ctrl+D)


##Install fish

allow for installing via `ppa` if using `ubuntu-minimal`

    sudo apt-get install python-software-properties

add `nightly` or `stable` repository for fish

    sudo add-apt-repository ppa:fish-shell/nightly-master
    sudo add-apt-repository ppa:fish-shell/release-2

update local repository list

    sudo apt-get update

install fish

    sudo apt-get install fish

change the default shell to fish (check where fish has been installed)

    chsh -s /usr/local/bin/fish

OR

    chsh -s /usr/bin/fish

change back to bash

    chsh -s /bin/bash

if locale errors are shown

    sudo locale-gen en_US en_US.UTF-8
    sudo dpkg-reconfigure locales

###install fisherman

install dependencies

    sudo apt-get install make

install fisherman

    curl -sL install.fisherman.sh | fish

see <http://fisherman.sh/> for more info