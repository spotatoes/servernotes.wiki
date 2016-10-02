#SSH Key Login
##Generate keys
- run `puttygen.exe` with parameters `SSH-2 RSA` and `2048 bits`
- generate a Key passhphrase using KeePass and enter it in (??? use existing user's password???) puttygen
- save public and private keys locally by clicking `Save public key` and `Save private key`

##Save private key locally
add private key to entry in KeePass as Attachment

##Save public key to server
first make directory `.shh` in `/home/user`

    cd /home/gabriel/.ssh`
    sudo nano authorized_keys`

paste the Public key as long text string into `nano` and save

##Secure .ssh directory
ensure all files are not group or world writeable

    chmod go-w $HOME $HOME/.ssh $HOME/.ssh/authorized_keys`

##Update SSH config
open config file

    sudo nano /etc/ssh/sshd_config

change following values

    RSAAuthentication yes
    PubkeyAuthentication yes
    ChallengeResponseAuthentication no
    PasswordAuthentication no

##reload ssh

    sudo /etc/init.d/ssh reload