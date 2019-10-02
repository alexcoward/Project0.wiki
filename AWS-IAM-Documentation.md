### We rely on AWS Identity and Access Management to allow team members to access our EC2 instance

### The following groups were created
1. Project0

### The Project0 group was given the following specific permissions, while the account owner retained permissions related to the EC2
1. AmazonVPCFullAccess (default) to allow group members to configure the VPC
2. EC2InstanceConnectSendSSHKey (custom) to allow group members to push their one time ssh public key to the EC2 instance

### The EC2InstanceConnectSendSSHKey policy was a custom policy defined in the following JSON

```
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": "ec2-instance-connect:SendSSHPublicKey",
      "Resource": "arn:aws:ec2:us-west-2:<account_number>:instance/<instance_id>",
      "Condition": {
        "StringEquals": {
          "ec2:osuser": "ubuntu"
        }
      }
    },
    {
      "Effect": "Allow",
      "Action": "ec2:DescribeInstances",
      "Resource": "*"
    }
  ]
}
```

### Users were added to the group and given an access key ID and secret key in which they may access the account

Via the console at:
[https://<account_number>.signin.aws.amazon.com/console](https://<account_number>.signin.aws.amazon.com/console)

Or through the AWS CLI by configuring the aws agent
```
$ aws configure
AWS Access Key ID [None]: AKIAIOSFODNN7EXAMPLE
AWS Secret Access Key [None]: wJalrXUtnFEMI/K7MDENG/bPxRfiCYEXAMPLEKEY
Default region name [None]: us-west-2
Default output format [None]: json
```

&larr; And then by invoking mssh
```
mssh ubuntu@i-001234a4bf70dec41EXAMPLE
```



