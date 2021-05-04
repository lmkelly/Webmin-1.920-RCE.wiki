### Walkthrough

#### [Here](https://medium.com/@knownsec404team/backdoor-exploration-of-webmin-remote-code-execution-vulnerabilities-cve-2019-15107-55234c0bd486) is a good article explaining how to use this exploit to send commands to the target server on a low level

This exploit only requires that the password reset function within password_change.cgi be enabled, or more specifically that passwd_mode=2 within the file. This is accomplished when provisioning the target with the following command
```
sudo sed -i s/passwd_mode=0/passwd_mode=2/g /etc/webmin/miniserv.conf;sudo service webmin restart
```