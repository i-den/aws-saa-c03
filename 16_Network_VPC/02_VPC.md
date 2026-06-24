# AWS VPC

## Default VPC

All accounts have a default VPC in each region.

Default VPC has internet connectivity and public subnets.

We also get public and private IPv4 DNS names

---

Soft limit of 5 VPCs per region.

Max. CIDR per region is 5, for each one:

- min size of /28 (16 IPs)
- max size of /16 (65,536 IPs)

AWS reserves 5 IPs in each subnet, first 4 and last 1.

- 10.0.0.0 - network address
- 10.0.0.1 - VPC router
- 10.0.0.2 - Amazon DNS
- 10.0.0.3 - for future use
- 10.0.0.255 - network broadcast address (no broadcasts in VPCs, but still reserved)

---

Internet Gateway

An Internet Gateway (IGW) is a horizontally scaled, redundant, and highly available VPC component that allows communication between instances in your VPC and the internet.

One to one relationship between VPC and IGW. Must also edit Route Tables

---

Bastion Host

EC2 instance that is used to access other instances in private subnets.

Usually placed in public subnet with a security group that allows SSH from trusted IPs.

---

NAT Instances (Network Address Translation)

- allows instances in private subnets to connect to the internet or other AWS services.
- must be launched in a public subnet
- must disable source/dest. check
- must have Elastic IP

![NAT](./pic/nat.png)

---

NAT Gateway

- managed service
- pay per hour and per GB processed
- created in specific AZ, uses Elastic IP
- can't be used by EC2 instance in the same subnet
- resilient within single AZ

---

Network ACLs (NACL)

- stateless, evaluated before security groups (return traffic must be allowed)
- control traffic in and out of subnet
- define rules, rules have number, lower number = higher priority
- recommend adding rules of increment of 100
- new NACL denies all traffic by default
- default NACL allows all in/out traffic

Ephemeral ports

- clients connect to a specific port
- they expect response to come back on a different port (that is an ephemeral port, opened on the client side)

---

VPC Peering

- private connection between two VPCs
- make them behave as if they are the same network
- must not have overlapping CIDR blocks
- VPC connection is NOT transitive
- update route tables to point to peered VPC

---

VPC Endpoints

- allows to connect to AWS services using private network, not the public one

![VPC Endpoints](./pic/vpc_ep.png)

Types:

- Interface Endpoints
  - ENI with private IP, uses AWS PrivateLink, for most services
  - paid

- Gateway Endpoints
  - for S3 and DynamoDB
  - add route to route table that points to endpoint
  - free

---

VPC Flow Logs

- capture information about IP traffic going to and from network interfaces in VPC
- can be created at
  - VPC level
  - subnet level
  - ENI level
- has
  - srcaddr
  - dstaddr
  - action (accept/reject)
- can query using
  - CloudWatch Logs Insights
  - Athena
  
---

Site-to-Site VPN

Needs

- Virtual Private Gateway on AWS side
- Customer Gateway on customer side
- Route Propagation for VPGW

Can connect using two IPs:

- Public IP of Customer Gateway
- NAT device (public IP) of Customer and gateway behind NAT

Can also connect multiple sites to AWS using CloudHub, needs dynamic routing

A Virtual Private Gateway (VGW) is the "VPN concentrator" on the AWS side of a connection. If you want to connect your on-premises data center to your AWS VPC, the VGW is the target sitting at the edge of your VPC.

- Think of it as the Internal Entrance specifically for private, encrypted traffic.
- The Rule: A Virtual Private Gateway can be attached to exactly one VPC at a time.

---

Direct Connect (DX)

- dedicated network connection from on-premises to AWS
- uses VPGW on AWS, needs Direct Connect location + router on customer side
- can connect to multiple VPCs using Direct Connect Gateway
- lowers bandwidth costs, more consistent network experience
- can have a Site-to-Site VPN as backup

---

Transit Gateway

- supports IP Multicast
- supports connection between thousands of VPCs and on-premises networks
- Regional, can work cross-region
- uses Route tables to control traffic
- Site-to-Site ECMP (Equal Cost Multi-Path) routing supported to connect
  - more than one VPN connection, more bandwidth

---

Traffic Mirroring

- capture and inspect network traffic, content inspection, threat monitoring, troubleshooting
- from source ENI to target ENI

---

Egress-Only Internet Gateway

- for IPv6 traffic
- allows outbound communication to the internet and prevents inbound communication from the internet
- need to update Route Tables

---

Networking Cost

![Cost](./pic/cost.png)

---


ENI

- Standard Networking.
- Basic Connectivity.
- General Purpose.

ENA

- High Speed (100Gbps).
- Enhanced Networking.
- Performance Apps.

EFA

- HPC / ML.
- OS Bypass / RDMA.
- Tightly Coupled.

VIF

- Direct Connect.
- Physical Connection.
