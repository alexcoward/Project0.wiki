### We rely on AWS Identity and Access Management to allow team members to access our EC2 instance

### Authorized users can sign into the console at:
[https://<account_number>.signin.aws.amazon.com/console](https://<account_number>.signin.aws.amazon.com/console)

### The following groups were created:
1. Project0

### The Project0 group was given the following permissions:
1. AmazonVPCFullAccess (default) to allow group members to configure the VPC
2. EC2InstanceConnectSendSSHKey (custom) to allow group members to push their one time ssh public key to the EC2 instance

The EC2InstanceConnectSendSSHKey policy was a custom policy defined as follows


***






