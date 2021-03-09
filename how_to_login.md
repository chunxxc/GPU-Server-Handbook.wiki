# Log in to the server via SSH 
After you have receive the confirm email from tha administrators, it is important that you log in to the server and get familiar with the system. All users access the server remotely [SSH](https://en.wikipedia.org/wiki/Secure_Shell) command. 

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

**When you log in to the server, the login password is typically not needed, but you are still advised to change it asap with comman 'passwd' once you are in.**

Once you are on the server, it is generally suggested to check up the server usage since we are operating under the [THE HONOR POLICY](the_honor_policy). There are several commands for this purpose that will be come in handy very often:

1.Check GPU status with 'nvidia-smi'. This will print the GPU status window (once) which shows useful information for all users, e.g. memory usage, GPU utility, list of process on GPU, GPU temperature. Memory usage tells you how much space is available and GPU utility tells you roughly how fast the new process will be processed. The list of process also shows each memory usage and the ID. Always check if you have a dead process stucked on GPU and try to kill it with command 'kill -9 processID'. The GPU temprature is usually under threshold, however, it's worth note that the shut down temprature is 84 celsius.

2.Check system status with 'htop'. This will show a dynamic window on which list of process and other information is showed, e.g. process ID, owner user, cpu usage, memory usage. Use this window to identify your process and check if it is alive. Quit the window by type 'q'.

## Log out the server with ctrl+d or type 'exit' ##

