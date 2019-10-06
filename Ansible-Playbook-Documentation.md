### The included Ansible file will perform the following actions on an Ubuntu Server image
1. Install Certbot (apache2), Apache2, Python and EC2 Instance Connect
2. Clone the Project 0 repo and move index.html and our group .png image into DocumentRoot (var/www/html)
3. Move default VirtualHost file 000-default.conf into /etc/apache2/sites-available (default site must be enabled)
4. Generate an OpenSSH keypair with the default values (4096 bits, rsa)
5. Deploy a new read-only public key to our team secrets GitHub repository using basic authentication
6. Clone the secrets repo and move the secrets into place on the server
7. Enable Apache2 module rewrite to redirect http traffic to https
8. Enable Apache2 module ssl so our server can handle https traffic
9. Restart the Apache2 server so that the new .conf files can be utilized

### Running the Ansible file in place (EC2 Server Environment)
1. Execute this script in the EC2 User Data field to install Ansible on the new EC2 instance
```
#!/bin/bash

sudo apt-get update
sudo apt-get upgrade -y
sudo apt-add-repository ppa:ansible/ansible -y
sudo apt-get update
sudo apt-get install ansible -y
``` 

2. Log onto the EC2 instance using SSH

3. 
