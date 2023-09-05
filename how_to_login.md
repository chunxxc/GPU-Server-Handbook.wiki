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

On your local machine with Window system, run Putty conlient and configure the IP address as 'gpu1.kth.se' and port 1024. Log in with the given username. You will need to give Putty your private key, and if you encrypted it using a passphrase, you will need to tell that to Putty too.

There are also way to [ssh with Windows terminal](https://docs.microsoft.com/en-us/windows/terminal/tutorials/ssh)
# After successful log in

**Please carefully read [THE HONOR POLICY](the_honor_policy) before you deploy any process on the server.**


## Log out the server with ctrl+d or type 'exit' ##

