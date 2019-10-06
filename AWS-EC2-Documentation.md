### Our groups EC2 instance is of the following AMI
Ubuntu Server 18.04 LTS (HVM), SSD Volume Type

### Our server is hosted in the following region
US-West-2 Oregon

### Our server has the following hard dependencies
1. apache2
2. certbot [https://certbot.eff.org/lets-encrypt/ubuntubionic-apache](https://certbot.eff.org/lets-encrypt/ubuntubionic-apache)
3. ec2-instance-connect [https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/ec2-instance-connect-set-up.html](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/ec2-instance-connect-set-up.html)

### EC2 User Data may be used to facilitate access/ setup of the EC2 instance via EC2 Instance Connect / Ansible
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

### Traffic is in allowed on the following ports
1. 80 HTTP
2. 443 HTTPS
3. 22 SSH

### Traffic is in allowed out the following ports
1. All ports

### The EC2 instance is NOT assigned an elastic IP

### Traffic destined to port 80 is redirected to port 443 via the following lines in the virtual host file. Note: apache2 module rewrite must be enabled.
```
RewriteEngine on
RewriteCond %{SERVER_NAME} =teamaerialcsun.gq [OR]
RewriteCond %{SERVER_NAME} =www.teamaerialcsun.gq
RewriteRule ^ https://%{SERVER_NAME}%{REQUEST_URI} [END,NE,R=permanent]
```

### SSL/TLS 
1. We use Certbot to generate and install a Lets Encrypt SSL/TLS certificate on our machine (Good for 60 days) then auto renews via cronjob. [https://certbot.eff.org/lets-encrypt/ubuntubionic-apache](https://certbot.eff.org/lets-encrypt/ubuntubionic-apache)
```
sudo certbot --apache
```

or manually generate new cert
```
sudo certbot certonly --apache
```

2. We add the following domains to the certificate  
    1.`teamaerialcsun.gq`  
    2.`www.teamaerialcsun.gq`

3. Certificate installation verification can next be assured by visiting
[https://www.ssllabs.com/ssltest/](https://www.ssllabs.com/ssltest/)

