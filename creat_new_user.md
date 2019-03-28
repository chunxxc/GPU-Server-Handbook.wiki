**This is guide to creat new user on server**
---
## ON SERVER
```
sudo adduser user_name (initialize password 123123123 and put info like full name and email in other)
sudo su user_name 
cd /home/user_name
mkdir .ssh
mv user_name_publickey.rsa /home/user_name/authorized_keys
```
