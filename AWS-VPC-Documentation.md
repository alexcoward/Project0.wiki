### The configuration for the Project 0 VPC includes the following:

- A size /16 IPv4 CIDR block. This provides 65,534 private IPv4 addresses.
- Three public subnets with size /19 IPv4 CIDR blocks. This provides 8190 private IPv4 addresses per subnet.
  - Public subnet 1 172.31.0.0/19
  - Public subnet 2 172.31.32.0/19 
  - Public subnet 3 172.31.64.0/19 
- Three private subnets with size /19 IPv4 CIDR blocks. This provides 8190 private IPv4 addresses per subnet.
  - Private subnet 1 172.31.128.0/19
  - Private subnet 2 172.31.160.0/19
  - Private subnet 3 172.31.192.0/19
- An Internet gateway. This connects the VPC to the Internet as well as other AWS services and performs network address translation (NAT) for instances that have been assigned public IPv4 addresses. (may edit)
- A web server instance in the private subnet. (may edit)
- A NAT gateway with its own Elastic IPv4 address of 100.20.132.149. NAT enables private IP internetworks that use nonregistered IP addresses to connect to the Internet. NAT translates the private (RFC1918) address in the internal network into legal routable addresses before packets are forwarded onto another network. (may edit/remove)
- A custom route table associated with the public subnet. This route table contains an entry that enables instances in the subnet to communicate with other instances in the VPC over IPv4, and an entry that enables instances in the subnet to communicate directly with the Internet over IPv4. (may edit/remove)
- The main route table associated with the private subnet. The route table contains an entry that will enable instances in the subnet to communicate with other instances in the VPC over IPv4, and an entry that enables instances in the subnet to communicate with the Internet through the NAT gateway over IPv4. (may edit)
- A set of DHCP options. 
  - domain-name-servers=AmazonProvidedDNS for instances that need to communicate over the VPC's Internet gateway. 
  - domain-name=us-west-2.compute.internal for communication between instances in the same network. 

