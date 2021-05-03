The build steps below were performed on xUbuntu server 20.04

## Manual Configuration

```
sudo apt update
sudo apt upgrade -y
sudo Apt install apache2 -y
sudo Apt install curl  -y
sudo apt install libauthen-pam-perl -y
sudo apt install apt-show-versions -y
sudo apt install libio-pty-perl -y
Sudo apt install python -y
wget https://netix.dl.sourceforge.net/project/webadmin/webmin/1.920/webmin_1.920_all.deb
sudo dpkg -i webmin_1.920_all.deb
sudo sed -i s/passwd_mode=0/passwd_mode=2/g /etc/webmin/miniserv.conf;sudo service webmin restart
```

## Ansible configuration