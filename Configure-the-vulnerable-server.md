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
t
```

## Ansible configuration

1. Create a copy of this repo on a machine that has SSH access to the target
2. Change the IP address listed in the [inventory file](https://github.com/lmkelly/Webmin-1.920-RCE/blob/master/ansible/inventory.txt) to that of the vulnerable server
3. Run the following commands on the vulnerable server to prepare it
```
sudo apt update
sudo apt upgrade -y
```
4. Install ansible
5. Execute the ansible playbook on the target
```
cd anible
ansible-playbook -i inventory.txt -u [target superuser] -K --ask-pass provision-target.yml
```