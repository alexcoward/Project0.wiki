The configuration for Project 0 includes a virtual private cloud (VPC) with 3 public subnets and 3 private subnets. It is recommended to place the web server in a public subnet in order to run a public-facing web application as we have done. Security and routing can be setup so that the web server will be able to communicate with instances in the private subnet.

Any instances in the public subnet can send outbound traffic directly to the Internet, whereas any instances in the private subnet can't. Instead, the instances in the private subnet can access the Internet by using a network address translation (NAT) gateway that resides in the public subnet. The Internet cannot establish connections entities within the private subnet.

The following diagram shows the key components of the configuration for Project 0.

![Service Diagram](https://github.com/alexcoward/Project0/blob/master/ServiceDiagram.png)

The configuration for Project 0 includes the following:

- A VPC with a size /16 IPv4 CIDR block. This provides 65,534 private IPv4 addresses.
- Three public subnets with size /19 IPv4 CIDR blocks. This provides 8190 private IPv4 addresses per subnet. A public subnet is a subnet that's associated with a route table that has a route to an Internet gateway.
- Three private subnets with size /19 IPv4 CIDR blocks. This provides 8190 private IPv4 addresses per subnet.
- An Internet gateway. This connects the VPC to the Internet and to other AWS services.
- A web server instance in the public subnet with a public IP address of 52.35.194.110 which enables it to be reached from the Internet.
- A NAT gateway with its own Elastic IPv4 address of 100.20.132.149 and a private IPv4 address of 172.31.31.9. Future instances in the private subnet will be able to send requests to the Internet through the NAT gateway over IPv4.
- A custom route table associated with the public subnet. This route table contains an entry that enables instances in the subnet to communicate with other instances in the VPC over IPv4, and an entry that enables instances in the subnet to communicate directly with the Internet over IPv4.
- The main route table associated with the private subnet. The route table contains an entry that will enable instances in the subnet to communicate with other instances in the VPC over IPv4, and an entry that enables instances in the subnet to communicate with the Internet through the NAT gateway over IPv4.

