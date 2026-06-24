# Storage

![EC2 Storage](pic/ec2_storage_general.png)

## Block storage

### Instance Store

- temporary block-level storage
- physically attached to the host computer
- data persists if the instance is rebooted
- data lost if the instance is stopped or terminated

Instance store is ideal for temporary storage of information that changes frequently, such as buffers, caches, scratch data, and other temporary content

### Root Volume

- By default, the Amazon EBS root volume for an instance is deleted when the instance terminates
- When you launch an instance, we create a root volume for the instance
- Root volume contains the image used to boot the instance
- Each instance has a single root volume

The AMI that you use to launch an instance determines the type of root volume

- Amazon EBS-backed AMI (Linux and Windows instances)
- Amazon S3-backed AMI (Linux instances only)

### Elastic Block Store (EBS)

- block-level storage volumes
- can attach multiple EBS volumes to an instance
- EBS Root volume is deleted when instance is terminated (by default)
- EBS volumes persist independently from the life of its associated instance
- can encrypt EBS volumes
- can create snapshots from EBS volumes (stored in Amazon S3)
- can create an EBS volume from a snapshot

## Object storage

- Amazon S3

## File storage

### Amazon EFS

- Linux instances only
- scalable file storage for use with Amazon EC2
- can be mounted on multiple instances simultaneously

### Amazon FSx

With Amazon FSx, you can launch, run, and scale feature-rich, high-performance file systems in the cloud. Amazon FSx is a fully-managed service that supports a wide range of workloads. You can choose between these widely-used file systems: Lustre, NetApp ONTAP, OpenZFS, and Windows File Server.

## File caching

Amazon File Cache is a fully managed, high-speed cache on AWS that's used to process file data, regardless of where the data is stored. Amazon File Cache serves as a temporary, high-performance storage location for data that's stored in on-premises file systems, AWS file systems, and Amazon Simple Storage Service (Amazon S3) buckets. You can use this capability to make dispersed datasets available to file-based applications on AWS with a unified view, and at high speeds—sub-millisecond latencies and high throughput
