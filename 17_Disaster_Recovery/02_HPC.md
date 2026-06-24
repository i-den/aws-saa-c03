# HPC

Data Management & Transfer

- AWS Direct Connect
  - Move GB/s of data to the cloud, over a private secure network

- Snowball & Snowmobile
  - Physical devices to transfer PBs of data to AWS

- AWS DataSync
  - move large amount of data between on-premises and S3, EFS, FSx

---

Compute & Network

- EC2 instances:
  - CPU optimized, GPU optimized
  - Spot instances / Spot fleets

- EC Placement Groups: cluster

**Elastic Fibre Adapter** (EFA)

- improved ENA for HPC, only for Linux
- great for tightly coupled workloads using MPI

---

Automation & Orchestration

- AWS Batch
  - fully managed batch processing at any scale
  - dynamically provisions the optimal quantity and type of compute resources

- AWS ParallelCluster
  - deploy and manage HPC clusters in the AWS cloud
  - can use EFA (improved Network Adapter)
