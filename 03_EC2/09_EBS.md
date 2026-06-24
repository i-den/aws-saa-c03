# Elastic Block Store (EBS)

EBS bound to specific AZ

Snapshot bound to Region

Network drive that you can attach to an EC2 instance while they run

## Volume Types

SSD-backed storage for transactional workloads

- General Purpose SSD (gp2 and gp3)
  - Transactional workloads
  - Virtual desktops
  - Medium-sized, single-instance databases
  - Low-latency interactive applications
  - Boot volumes
  - Development and test environments
  - No Multi-Attach

- Provisioned IOPS SSD (io1 and io2)
  - (io2) Consistent sub-millisecond latency with average latency under 500 microseconds
  - (io2) Sustained IOPS performance
  - (io2) More than 80,000 IOPS or 2,000 MiB/s of throughput
  - Workloads that require sustained IOPS performance or more than 16,000 IOPS
  - I/O-intensive database workloads
  - Supported for Multi-Attach

HDD-backed storage for throughput intensive workloads

- Throughput Optimized HDD (st1)
  - Big data
  - Data warehouses
  - Log processing

- Cold HDD (sc1)
  - Throughput-oriented storage for data that is infrequently accessed
  - Scenarios where the lowest storage cost is important
  
- Magnetic (standard)

## Scalability

- you can use Elastic Volumes operations to dynamically increase capacity or tune performance, with no downtime
- you can dynamically increase size, modify the provisioned IOPS capacity, and change volume type on live production volumes

## Backup and recovery

– When you create an EBS volume in an Availability Zone, it is automatically replicated within that zone to prevent data loss due to a failure of any single hardware component.

## Amazon Data Lifecycle Manager

Specialized "Set-and-Forget" automation engine specifically for the EC2/EBS family

DLM creates Lifecycle Policies that automate the "Creation -> Retention -> Deletion" cycle for:

1. EBS Snapshots: Individual volumes or all volumes attached to an instance.
2. EBS-backed AMIs: It can automate the creation of Machine Images (which include the snapshot of the root volume and configuration)
3. Cross-Region Copying: It can automatically copy those snapshots to a different AWS Region for Disaster Recovery.

- automates the creation, retention, and deletion of Amazon Elastic Block Store (EBS) snapshots. It simplifies EBS volume management by allowing you to define policies that govern the lifecycle of these snapshots, ensuring regular backups are created and obsolete snapshots are automatically removed
