We use EC2 Instance connect to allow team members to access our EC2 instance 

### 1. You must first locally install the AWS CLI
[https://docs.aws.amazon.com/cli/latest/userguide/install-bundle.html](https://docs.aws.amazon.com/cli/latest/userguide/install-bundle.html)

### 2. Setup the AWS CLI locally
[https://docs.aws.amazon.com/polly/latest/dg/setup-aws-cli.html](https://docs.aws.amazon.com/polly/latest/dg/setup-aws-cli.html)

### 3. Next you must locally install the EC2 Instance Connect CLI
[https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/ec2-instance-connect-set-up.html](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/ec2-instance-connect-set-up.html)

### 4. Finally you can connect using the mssh API
[https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/ec2-instance-connect-methods.html](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/ec2-instance-connect-methods.html)

### Our EC2 Instance Connect has the following hard dependencies
1. EC2-Instance Connect installed on the remote server
2. Correct IAM permissions for user to push ssh key to server