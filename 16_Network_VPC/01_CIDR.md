# CIDR

Classless Inter-Domain Routing (CIDR) is a method for allocating IP addresses and routing Internet Protocol packets. It was introduced in 1993 to replace the previous system based on classes A, B, and C networks.

Consists of

- Base IP (e.g., 192.168.1.0)
- Subnet Mask (e.g., /24)

Private IP Ranges:

- 10.0.0.0/8 (big networks)
- 172.16.0.0/12 (medium networks)
  - 172.31.255.255
  - AWS default VPC
- 192.168.0.0/16 (small networks)
