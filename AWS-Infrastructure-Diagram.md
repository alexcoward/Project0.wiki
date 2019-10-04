The configuration for Project 0 includes a virtual private cloud (VPC) with 3 public subnets and 3 private subnets. There are 3 availability zones, with 1 public and 1 private subnet within each to increase availability. Any instances in the public subnet can send outbound traffic directly to the Internet, whereas any instances in the private subnet can't. Instead, the instances in the private subnet can access the Internet by using a network address translation (NAT) gateway that resides in the public subnet. The Internet cannot establish connections to entities within the private subnet.

### The following diagram shows the key components of the configuration for Project 0:

![Service Diagram](https://github.com/alexcoward/Project0/blob/master/ServiceDiagram2.png)
