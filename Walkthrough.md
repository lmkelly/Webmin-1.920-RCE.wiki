### Walkthrough

#### [Here](https://medium.com/@knownsec404team/backdoor-exploration-of-webmin-remote-code-execution-vulnerabilities-cve-2019-15107-55234c0bd486) is a good article explaining how to use this exploit to send commands to the target server on a low level

This exploit only requires that the password reset function within password_change.cgi be enabled, or more specifically that passwd_mode=2 within the file. This is accomplished when provisioning the target with the following command
```
sudo sed -i s/passwd_mode=0/passwd_mode=2/g /etc/webmin/miniserv.conf;sudo service webmin restart
```
#### For a full writeup of how to provision the target see [[Configure the vulnerable server]]

Once the server is vulnerable you can run any command on it as root either through a script provided in [[Exploit vulnerable server]] or using metasploit.

After installing the required packages on your remote machine, download the script using wget and then compile it.

Here is a screenshot of it in action

![Capture](https://user-images.githubusercontent.com/45275395/116949344-e9cf4180-ac4f-11eb-889c-cf1dc90a0440.PNG)

If you want to use the metasploit module to open a command shell follow the directions outlined in the last section of [[Exploit vulnerable server]]. After setting all the variables it will create a reverse shell like the following screenshot.

![Capture](https://user-images.githubusercontent.com/45275395/116949447-39157200-ac50-11eb-9455-07bcaffc8f65.PNG)

