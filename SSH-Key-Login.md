# SSH Key Login
## Generate keys
- run PuTTY Key Generator (`puttygen.exe`) with parameters `SSH-2 RSA` and `2048 bits`
- generate a strong password in KeePass and enter it as the `Key passphrase`
- save public and private keys locally by clicking `Save public key` and `Save private key`

## Save private key locally
- ensure [KeeAgent](http://lechnology.com/software/keeagent/) plugin is installed
- embed private key in KeePass entry as a `File attachment`
- open the KeeAgent tab and tick the `Allow KeeAgent to use this entry` box, ensuring the right attachment is selected

## Save public key to server
first make directory `.shh` in `/home/user` - make sure to log in with `gabriel` not `root` and see http://unix.stackexchange.com/questions/36540/why-am-i-still-getting-a-password-prompt-with-ssh-with-public-key-authentication#36687

    cd /home/gabriel/
    mkdir .ssh
    cd .ssh
    sudo nano authorized_keys

paste the Public key as long text string into `nano` and save

## Secure .ssh directory
ensure all files are not group or world writeable

    chmod go-w $HOME $HOME/.ssh $HOME/.ssh/authorized_keys

## Update SSH config
open config file

    sudo nano /etc/ssh/sshd_config

change following values

    RSAAuthentication yes
    PubkeyAuthentication yes
    ChallengeResponseAuthentication no
    PasswordAuthentication no

## reload ssh

    sudo /etc/init.d/ssh reload

Ubuntu 16:

    sudo systemctl reload ssh