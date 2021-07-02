#Ubuntu 20.04

## Parameters
* [HOSTNAME] = domain.com
* [ROOTUSER] = root
* [USERNAME] = administrator
* [USEREMAIL] = administrator@domain.com
* [BOTNAME] = Somebot
* [DATABASENAME] = Mordor
* [DATABASEUSER] = administrator
* [DATABASEPASS] = abcd1234

## Server Setup
* login [ROOTUSER]
```bash
#set hostname  
hostname  
hostnamectl set-hostname [HOSTNAME]  
hostnamectl 
vi /etc/hostname 
  [HOSTNAME] 
vi /etc/hosts 
  [IPADDRESS] [HOSTNAME] [NAME] 
```
```bash
#create user, add ssh key, lock root password, update sshd_config  
adduser [USERNAME]
usermod -aG sudo [USERNAME]
su - [USERNAME]
sudo whoami
mkdir ~/.ssh
chmod 700 ~/.ssh
vi ~/.ssh/authorized_keys
  [AUTH_KEY]
chmod 600 ~/.ssh/authorized_keys
exit
passwd -l root
sudo vi /etc/ssh/sshd_config
    Port 22
    PermitRootLogin no
    PubkeyAuthentication yes
    AuthorizedKeysFile .ssh/authorized_keys .ssh/authorized_keys2
    PasswordAuthentication no
    PermitEmptyPasswords no
    ChallengeResponseAuthentication no
/etc/init.d/ssh restart
exit
```
* Login [USERNAME]
```bash
#install fail2ban/sendmail
sudo apt-get update
sudo apt-get install fail2ban
sudo apt-get install sendmail
#sudo vi /etc/mail/sendmail.conf
sudo sendmailconfig
```
```bash
#configure fail2ban/sendmail
sudo vi /etc/default/ufw
IPV6=yes
sudo ufw default deny incoming
sudo ufw default allow outgoing
sudo ufw allow http
sudo ufw allow https
sudo ufw allow ssh
sudo ufw enable
sudo ufw status
sudo fail2ban-client status
cd /etc/fail2ban
sudo cp jail.conf jail.local
sudo vi jail.local
  ignoreip = 127.0.0.1
  bantime  = 3600
  maxretry = 3 
  destemail = [USEREMAIL]
  action = %(action_mw)s 
sudo /etc/init.d/fail2ban restart
```