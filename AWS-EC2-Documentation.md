### Our groups EC2 instance is of the following AMI
Ubuntu Server 18.04 LTS (HVM), SSD Volume Type

### Our server is hosted in the following region
US-West-2 Oregon

### Our server has the following hard dependencies
1. apache2
2. certbot [https://certbot.eff.org/lets-encrypt/ubuntubionic-apache](https://certbot.eff.org/lets-encrypt/ubuntubionic-apache)
3. ec2-instance-connect [https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/ec2-instance-connect-set-up.html](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/ec2-instance-connect-set-up.html)

### Traffic is in allowed on the following ports
1. 80 HTTP
2. 443 HTTPS
3. 22 SSH

### Traffic is in allowed out the following ports
1. All ports

### The EC2 instance is assigned an elastic IP

`insert IP here`

### Traffic destined to port 80 is redirected to port 443 via the following lines in the virtual host file
```
<VirtualHost *:80>
  ServerName teamaerialcsun.gq
  ServerAlias www.teamaerialcsun.gq
  Redirect permanent / https://www.teamaerialcsun.gq/
</VirtualHost>
```

### SSL/TLS 
1. We use Certbot to generate and install a Lets Encrypt SSL/TLS certificate on our machine (Good for 60 days) then auto renews via cronjob
```
sudo certbot --apache
```

2. We add the following domains to the certificate  
    1.`teamaerialcsun.gq`  
    2.`www.teamaerialcsun.gq`

3. Certificate installation verification can next be assured by visiting
[https://www.ssllabs.com/ssltest/](https://www.ssllabs.com/ssltest/)

