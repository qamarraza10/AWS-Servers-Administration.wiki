
## SSH Access to server
### Creating a new user in server and SSH access from MAC Terminal:
In this scenario we already have SSH access as a root user on 1 laptop and now we want to give access to a new user in another department for testing his code on our server:

--//To list all the regular users:
* awk -F: '$3 >= 1000 { print $1 }' /etc/passwd

**Server Side**:
* sudo adduser username
--//for user to have administrative privileges:
* sudo usermod -aG wheel username
* su - username
* mkdir -p ~/.ssh
* chmod 700 ~/.ssh

--//Edit file to add the public_key:
* nano ~/.ssh/authorized_keys  

--//To set the correct permissions for key file and dir:
* chmod 600 ~/.ssh/authorized_keys
* chmod 700 ~/.ssh


**User Side:**
--//run on terminal:
* ssh-keygen -t rsa   

--//this is the default path created for pub-key: /Users/your_username/.ssh/id_rsa.pub  

--//copy and share it to add in authorized keys:
* cat ~/.ssh/id_rsa.pub
* ssh username@public_ip_of_server