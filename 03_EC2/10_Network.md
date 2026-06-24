# EC2 Network

## Elastic IPs

- up to 5 Elastic IPs per region (can request more)
- static IPv4 address designed for dynamic cloud computing

## Placement Groups

Placement groups are optional. If you don't launch your instances into a placement group, EC2 tries to place the instances in such a way that all of your instances are spread out across the underlying hardware to minimize correlated failures

Placement Groups in AWS EC2 are a way to influence the placement of a group of interdependent instances to meet the needs of your workload. There are three types of placement groups:

**Cluster Placement Group**:

- Logical grouping of instances within a single Availability Zone
- Instances are not isolated to a single rack
- recommended for applications that need low network latency, high network throughput, or both
- recommended when the majority of the network traffic is between the instances in the group

If you try to add more instances to the placement group later, or if you try to launch more than one instance type in the placement group, you increase your chances of getting an insufficient capacity error

![Cluster](pic/pg_cluster.png)

---

**Partition Placement Group**:

Reduce the likelihood of correlated hardware failures for your application

A partition placement group can have partitions in multiple Availability Zones in the same Region

- EC2 divides each group into logical segments called partitions
- each partition within a placement group has its own set of racks
- Each rack has its own network and power source
- No two partitions within a placement group share the same racks, allowing you to isolate the impact of hardware failure within your application

![Partition](pic/pg_partition.png)

- can be used to deploy large distributed and replicated workloads, such as HDFS, HBase, and Cassandra, across distinct racks

---

**Spread Placement Group**:

group of instances that are each placed on distinct physical hardware

A rack level spread placement group can span multiple Availability Zones in the same Region

limited to 7 instances per AZ per placement group

- Spread placement groups are recommended for applications that have a small number of critical instances that should be kept separate from each (high availability web servers, or a small number of database instances)

The following image shows seven instances in a single Availability Zone that are placed into a spread placement group. The seven instances are placed on seven different racks, each rack has its own network and power source

![Spread](pic/pg_spread.png)

## Elastic Network Interfaces (ENI)

represents a virtual network card

bound to a specific AZ

default ENI created with every EC2 instance, terminated with the instance

has the following:

- primary private IPv4 address
- one or more secondary private IPv4 addresses
- one Elastic IP address per private IPv4 address
- one public IPv4 address
- one or more security groups
- a MAC address

---

ЕНА

The Elastic Network Adapter (ENA) is essentially the "High-Performance" version of a standard ENI. For the SAA-C03 exam, you need to associate it with Enhanced Networking.

While a standard ENI gets the job done for basic apps, ENA is what you use when your application needs to handle massive amounts of data or requires very consistent, low latency.

You might see "Enhanced Networking" mentioned in two ways. AWS loves to test if you know which one is the modern choice:

- ENA (Elastic Network Adapter): The modern standard. Supports up to 100 Gbps. Used by almost all current-generation instances (C5, M5, R5, T3, etc.).
- Intel 82599 VF (Virtual Function): The legacy version. Supports up to 10 Gbps. You'll only see this for older instance types like C3, R3, or I2.

Exam Rule: If the question asks for the "best performance for modern instances," choose ENA.

---

EFA

It is the highest-tier network interface provided by AWS, specifically designed for HPC (High-Performance Computing) and Machine Learning workloads. On the SAA-C03 exam, EFA is almost always the answer when the question mentions "scientific modeling," "weather forecasting," or "tightly coupled clusters."

- The Problem: Standard networking (TCP/IP) requires the Operating System (Kernel) to process every packet. This creates "overhead" and jitter (random delays).
- The EFA Solution: EFA allows the application to talk directly to the hardware, bypassing the OS kernel entirely.
- The Result: It achieves microsecond latency and massive throughput, which is essential when thousands of CPUs need to work together as if they were one single giant computer.

- Linux Only: EFA currently only supports Linux-based Amazon Machine Images (AMIs).
- Instance Support: Only available on high-end, compute-optimized or GPU instances (e.g., C5n, P3dn, P4d, G4).
- Security Groups: EFA requires a Security Group with a "Self-Referencing" rule. It must allow all inbound/outbound traffic from itself to function correctly.
- Placement Groups: To get the true benefit of EFA, instances should be in a Cluster Placement Group (putting them physically close together in the data center).

## Hibernate

in memory RAM written to a file in root EBS volume

the root EBS volume must be encrypted, saved for up to 60 days

good for:

- long running processes
- services that take time to start up

## EFS

Linux only, managed NFS that can be mounted to multiple EC2 instances

multiple AZs within a region

highly available and durable, scalable storage, expensive

Performance:

- 1000s of IOPS, 10GB/s throughput
- grows to petabytes network file system
- modes:
  - General Purpose (latency sensitive use cases, web serving, content management systems)
  - Max I/O (highly parallelized applications, big data, media processing)
  - Throughput modes:
    - Bursting Throughput (default, scales with size of file system)
    - Provisioned Throughput (independent of size of file system)
    - Elastic Throughput (automatically scales up and down based on workload)

Storage classes:

- Standard (frequently accessed files)
- Infrequent Access (IA) (lower cost for files not accessed often, but with a fee for retrieval)
- Archive (long-term storage, lowest cost, with a fee and delay for retrieval)

can implement lifecycle management to move files between storage classes based on last access time

### Additional

VIF

couple of VIFs, Private VIFs are for Direct Connect to connect to your VPCs, Public VIFs are for Direct Connect to connect to AWS public services (S3, DynamoDB, etc.)

- In the world of AWS Direct Connect (DX), a Virtual Interface (VIF) is the logical connection that allows your traffic to actually flow over the physical fiber optic cable.
- If the Direct Connect is the "Physical Pipe," the VIFs are the "Specific Channels" inside that pipe. You cannot send data over a DX connection without creating at least one VIF.

On the exam, you'll often see the Direct Connect Gateway (DXGW) paired with VIFs.

The Scenario: You have a DX connection in Virginia (us-east-1) but you need to talk to a VPC in Tokyo (ap-northeast-1).

The Solution: Use a Private VIF to a Direct Connect Gateway. The DXGW is a global resource that bridges the gap between your physical connection and remote regions.

---

ENI

- bound to AZ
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