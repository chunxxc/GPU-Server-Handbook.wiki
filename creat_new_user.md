# Create a new user in the server

This guide describes the steps to add a user with username `*username*` in `gpu1.ee.kth.se`. We first use the built-in command `sudo adduser *username*`, and when prompted, we initialize the user record with the full name and e-mail, and a simple password that we urge the user to change as soon as possible using the `passwd` command (e.g., `123123123`). Note that this password will only protect the user from impersonation by other users in the server, because remote secure shell ([SSH](https://en.wikipedia.org/wiki/Secure_Shell)) access is restricted to [public-key authentication](https://en.wikipedia.org/wiki/Public-key_cryptography).

We next create the user's fast-data folder inside the SSD drive (see [[Hardware]]), `sudo mkdir /data/*username*`, assign its ownership to the user and her/his group, and link it in her/his home folder `sudo ln -s /data/*username* /home/*username*/fast_data`.

Finally, we configure the public-key authentication for the user. The server is configured to look for `*username*`'s public key in `/home/*username*/.ssh/authorized_keys` (see the file `/etc/ssh/sshd_config` where this is configured). For that, we ask the user to generate a 4096-bit [RSA](https://en.wikipedia.org/wiki/RSA_(cryptosystem)) key pair and send us the public key. Here, we urge the user to encrypt the private key with a passphrase to protect the system if the user looses it (this is the default option when generating it). Once we obtain the public key (which we suppose here is in our own home directory and has name `*publickey*`), we move it to its proper location by shortly impersonating the user `sudo su *username*`, `mkdir ~/.ssh`, `cp *publickey ~/.ssh/authorized_keys`, `exit`.

The following [bash](https://en.wikipedia.org/wiki/Bash_(Unix_shell)) script does all of the above (with the exception of moving public key files) for each new username provided as an argument (**use at your own risk**).
```
#!/bin/bash
for uname in "$@"
do
    echo "Creating user $uname"
    sudo adduser $uname
    sudo mkdir /data/$uname
    sudo chown -R $uname:$uname /data/$uname
    sudo ln -s /data/$uname /home/$uname/fast_data
done
```
