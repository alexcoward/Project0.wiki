The configuration for Project 0 includes a virtual private cloud (VPC) with 3 public subnets and 3 private subnets. There are 3 availability zones, with 1 public and 1 private subnet within each to increase availability. Any instances in the public subnet can send outbound traffic directly to the Internet, whereas any instances in the private subnet can't. Instead, the instances in the private subnet can access the Internet by using a network address translation (NAT) gateway that resides in the public subnet. The Internet cannot establish connections to entities within the private subnet.

### The following diagram shows the key components of the configuration for Project 0:

![Service Diagram](https://github.com/alexcoward/Project0/blob/master/ServiceDiagram2.png)

### The configuration for Project 0 includes the following:

- A VPC with a size /16 IPv4 CIDR block. This provides 65,534 private IPv4 addresses.
- Three public subnets with size /19 IPv4 CIDR blocks. This provides 8190 private IPv4 addresses per subnet. A public subnet is a subnet that's associated with a route table that has a route to an Internet gateway.
- Three private subnets with size /19 IPv4 CIDR blocks. This provides 8190 private IPv4 addresses per subnet.
- An Internet gateway. This connects the VPC to the Internet and to other AWS services.
- A web server instance in the private subnet.
- A NAT gateway with its own Elastic IPv4 address of 100.20.132.149. NAT enables private IP internetworks that use nonregistered IP addresses to connect to the Internet. NAT translates the private (RFC1918) address in the internal network into legal routable addresses before packets are forwarded onto another network.
- A custom route table associated with the public subnet. This route table contains an entry that enables instances in the subnet to communicate with other instances in the VPC over IPv4, and an entry that enables instances in the subnet to communicate directly with the Internet over IPv4.
- The main route table associated with the private subnet. The route table contains an entry that will enable instances in the subnet to communicate with other instances in the VPC over IPv4, and an entry that enables instances in the subnet to communicate with the Internet through the NAT gateway over IPv4.

