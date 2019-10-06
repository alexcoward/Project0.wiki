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

### Running the Ansible file in place (EC2 Server Environment) to stand up the website
1. Execute this script in the EC2 User Data field to install Ansible on the new EC2 instance
```
#!/bin/bash

sudo apt-get update
sudo apt-get upgrade -y
sudo apt-add-repository ppa:ansible/ansible -y
sudo apt-get update
sudo apt-get install ansible -y
``` 

Or if you wish to connect using EC2 Instance Connect

```
#!/bin/bash

sudo apt-get update
sudo apt-get upgrade -y
sudo apt-add-repository ppa:ansible/ansible -y
sudo apt-get update
sudo apt-get install ansible -y
sudo apt-get install ec2-instance-connect
``` 


2. SSH into the EC2 instance, or configure EC2 Instance connect in IAM console and use MSSH to SSH into the server

3. Clone the Project0 repo

4. Run the Ansible file project0.yml on the server
```
ansible-playbook project0.yml
```

5. You will be prompted to enter the following information after running the Ansible file

```
The name of the repo where the secrets are stored
```
```
Your GitHub username
```
```
Your GitHub password
```
```
A one time SIX DIGIT password 
```

Note: Authentication will fail if you are not a contributor / owner of the secrets repo.

6. Alter the two A records for teamaerialcsun.gq in Route53 to point to the new EC2 public IPV4 address

7. Verify SSL state (teamaerialcsun.gq) by visiting  
[https://www.ssllabs.com/ssltest/](https://www.ssllabs.com/ssltest/)

### Experimental: Running the Ansible file remotely (EC2 Server Environment) to stand up the website 
1. You may need to alter the Ansible file as follows (assuming you have added the remote IP in your Ansible hosts file
```
remote_user: ubuntu
```

2. Clone the Project0 repo

3. Run the Ansible file project0.yml locally
```
ansible-playbook project0.yml
```

4. You will be prompted to enter the following information after running the Ansible file

```
The name of the repo where the secrets are stored
```
```
Your GitHub username
```
```
Your GitHub password
```
```
A one time SIX DIGIT password 
```

Note: Authentication will fail if you are not a contributor / owner of the secrets repo.

5. Alter the two A records for teamaerialcsun.gq in Route53 to point to the new EC2 public IPV4 address

6. Verify SSL state (teamaerialcsun.gq) by visiting  
[https://www.ssllabs.com/ssltest/](https://www.ssllabs.com/ssltest/)
