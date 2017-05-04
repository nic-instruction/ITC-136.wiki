
```bash
apt-get install vim
apt-get install openssh-server
cd /etc/ssh
ls -ltra
  cp sshd_config sshd_config.orig
  vim sshd_config
```
The change you will make is to uncomment line 52: 
```
#PasswordAuthentication yes
```
so that it becomes 
```
PasswordAuthentication yes
``` 
```
   pwd
   ls -l
 
  diff sshd_config sshd_config.orig

systemctl restart sshd
```   

