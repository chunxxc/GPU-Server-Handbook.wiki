**This is guide to log in
---
After you have receive the confirm email from tha administrators, it is important that you log in to the server and change your password as soon as possible. All users access the sever remotely [SSH](https://en.wikipedia.org/wiki/Secure_Shell) command. To log in the server, on your local machine:

## Linux
```
ssh you_username@gpu1.ee.kth.se -p 1024 -i path_to_your_private_key
```
*If you generated the key with ssh-keygen, its path is most likely to be 'home/.ssh/YOUR_LOCAL_USERNAME'
