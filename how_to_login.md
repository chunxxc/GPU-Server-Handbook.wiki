# Log in to the server via SSH 
After you have receive the confirm email from tha administrators, it is important that you log in to the server and get familiar with the system. All users access the server remotely [SSH](https://en.wikipedia.org/wiki/Secure_Shell) command. 

**Login password not needed.**
## Linux & MacOS 
On your local machine with linux/MacOS, open a terminal and type:
```
# access to gpu1 machine
ssh you_username@gpu1.ee.kth.se -p 1024 -i path_to_your_private_key
# access to dgx machine
ssh you_username@ise-dgx.ee.kth.se -p 1024 -i path_to_your_private_key
```
> If you generated the key with ssh-keygen, its path is most likely to be 'home/.ssh/YOUR_LOCAL_USERNAME'**
## Windows 

On your local machine with a Windows system, run Putty client and configure the IP address as 'gpu1.kth.se' and port 1024. Log in with the given username. You will need to give Putty your private key, and if you encrypted it using a passphrase, you will need to tell that to Putty, too.

There are also ways to [ssh with Windows terminal](https://docs.microsoft.com/en-us/windows/terminal/tutorials/ssh)
# After successful login
The server is with Linux OS and only allows interaction through the terminal. There are plenty guides online to get familiar with it, e.g. [command line for beginners](https://ubuntu.com/tutorials/command-line-for-beginners#3-opening-a-terminal).
## Transfer data between local and server ##
Two commands are useful when transferring data back and forth:```scp``` and ```sshfs```.

```scp``` (secure copy) [man](https://man.archlinux.org/man/ssh.1) can copy files/directories in both directions. Examples:
```
scp -P port file1.txt user@server:targetfolder/file1.txt #copy local file1.txt to server under target folder as file1.txt
scp -P port -r user@server:directory/ localdirectory/ #copy entire target directory on the server to local computer as folder localdirectory
```

```sshfs``` (ssh filesystem) [man](https://man.archlinux.org/man/sshfs.1) can mount a filesystem (i.e. directory and its subdirectories) between local and host in both directions. Note that it is not exact a copy, meaning the files still physically exited in its original location. However, the changes you made in one location will be synced immediately to the other. Example:
```
sshfs -p port user@server:directory/ localdirectory/ #mount the directory on server to local as localdirectory/, note that the localdirectory must be empty pre-mounting. 
```
Check our other pages [[Using Python]] for more Python-related commands.

**Please carefully read [THE HONOR POLICY](Policy) before you deploy any process on the server.**
## Log out the server with ctrl+d or type 'exit' ##

