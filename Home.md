
## SSH Access to server from MAC terminal
### Creating a new user in server and SSH access from MAC Terminal:
In this scenario we already have SSH access as a root user on 1 laptop and now we want to give access to a new user in another department for testing his code on our server:

--//To list all the regular users:
* awk -F: '$3 >= 1000 { print $1 }' /etc/passwd

**Server Side**:
* sudo adduser username
--//for user to have administrative privileges:
* sudo usermod -aG wheel username
* su - username
* ls -a ~
* mkdir -p ~/.ssh
* chmod 700 ~/.ssh

--//Edit file to add the public_key:
* nano ~/.ssh/authorized_keys
* cat ~/.ssh/authorized_keys

--//To set the correct permissions for key file and dir:
* chmod 600 ~/.ssh/authorized_keys
* chmod 700 ~/.ssh

--//Add new created user in the authorized users name list:
* sudo nano /etc/ssh/sshd_config

**User Side:**
--//run on terminal:
* ssh-keygen -t rsa   

--//this is the default path created for pub-key: /Users/your_username/.ssh/id_rsa.pub  

--//copy and share it to add in authorized keys:
* ls .ssh
* cat ~/.ssh/id_rsa.pub
* ssh username@public_ip_of_server

----------------------------------

### For Troubleshooting::
--//to check the live logs e.g when ssh request is made but it's saying permission denied:
* sudo tail -f /var/log/secure

### For Port Forwarding/Tunnel::
--//To access the data base on the browser:
* (http://localhost:8080/mysql/index.php)
* In SecureCRT go to session manager> sessions>right click & open properties of server>port forwarding>add>name: PhPmyAdmin>local port:8080>remote port:8080

Note: if not able to access, quit session and open session again after configuring the port forwarding.


### Optional::

#### Disable Password Authentication for Additional Security

1. Edit the SSH configuration file on the CentOS server (from your first laptop or MacBook): 
* sudo nano /etc/ssh/sshd_config

2. Look for these parameters in file and set them as follows: 
* PasswordAuthentication no
* PermitRootLogin no
* PubkeyAuthentication yes

3. Restart the SSH service for the changes to take effect:
* sudo systemctl restart sshd

Now, only users with valid SSH keys can log in, providing extra security for your server.
