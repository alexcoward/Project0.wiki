### Our groups EC2 instance is of the following AMI
Ubuntu Server 18.04 LTS (HVM), SSD Volume Type

### Our server has the following hard dependencies
1. apache2
2. certbot [https://certbot.eff.org/lets-encrypt/ubuntubionic-apache](https://certbot.eff.org/lets-encrypt/ubuntubionic-apache)
3. ec2-instance-connect [https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/ec2-instance-connect-set-up.html](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/ec2-instance-connect-set-up.html)

### Traffic is in allowed on the following ports:
1. 80 HTTP
2. 443 HTTPS
3. 22 SSH

### Traffic is in allowed out the following ports:
1. All ports
