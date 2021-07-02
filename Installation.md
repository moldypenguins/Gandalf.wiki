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
```javascript
  #set hostname  
  hostname  
  hostnamectl set-hostname [HOSTNAME]  
  hostnamectl 
  vi /etc/hostname 
    [HOSTNAME] 
  vi /etc/hosts 
    [IPADDRESS] [HOSTNAME] [NAME] 
```