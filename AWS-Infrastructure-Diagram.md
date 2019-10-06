### The infrastructure for Project 0 includes the following
1. One virtual private cloud (VPC) located in Region US West Oregon.
2. Three availability zones.
   - us-west-2a
   - us-west-2b
   - us-west-2c
3. Three public subnets and three private subnets. One public and one private subnet is within each zone to increase availability. Any instances in the public subnet can send outbound traffic directly to the Internet, whereas any instances in the private subnet can't. The Internet cannot establish connections to entities within the private subnet.
   - Public subnet 1
   - Public subnet 2
   - Public subnet 3
   - Private subnet 1
   - Private subnet 2
   - Private subnet 3
4. One EC2 instance virtual web server type t2.micro located in Public subnet 1. 
5. One security group applied to the EC2 instance. It allows inbound http, https, and ssh traffic. It allows all outbound traffic.
6. Two routing tables.
   - Main route table
   - Custom route table 
7. One internet gateway. It provides a target in the VPC route tables for internet-routable traffic and performs network address translation (NAT) for instances that have been assigned public IPv4 addresses. 
8. AWS Route 53 which connects user requests to infrastructure running in AWS.

### The following diagram shows the components of the infrastructure for Project 0:

![Service Diagram](https://github.com/alexcoward/Project0/blob/master/ServiceDiagram2.png)

![Service Diagram](https://github.com/alexcoward/Project0/blob/master/ServiceDiagram3.png)
