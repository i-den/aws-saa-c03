# Storage Extras

Edge computing

- run compute and storage closer to end-users to reduce latency and improve performance
- process data while being created (truck, ship, mining)

AWS Snowball

- at the edge, can migrate while disconnected from network
- physical device, migrate on-prem, then ship device to AWS
- secure, portable devices to collect and transfer large amounts of data into and out of AWS
- Storage optimized (104 VCPUs, 416 GB mem, 210 TB disk)
- Compute optimized (104 VCPUs, 416 GB mem, 28 TB disk)

---

AWS FSx

- launch third party FS in AWS as fully managed service

FSx for Windows File Server

- supports SMB and NTFS
- integrates with Active Directory
- can be mounted on Linux
- supports Microsoft Distributed File System (DFS) - group files across multiple FS (one on-prem, one in the cloud)
- can be multi-AZ
- can be backed up automatically to S3

Lustre

- paralell distributed file system, large scale cluster computing
- machine learning, high performance computing (HPC), video processing
- seamless integration with S3
  - can read S3 as file system
  - can write back to S3
- can be used from on-prem servers (VPN or Direct Connect)

- scratch (new FS)
  - temporary storage
  - not replicated
  - 6x faster

- persistent
  - long-term storage
  - long-term processing, sensitive data
  - data replicated within AZ
  - replace failed files within minutes

NetApp ONTAP

- FS compatible with NFS, SMG, iSCSI protocol
- move workloads running on ONTAP or NAS to AWS
- storage shrinks or grows automatically
- supports deduplication, compression, thin provisioning
- Point in Time cloning

OpenZFS

- compatible only with NFS
- move workloads running on ZFS to AWS
- point in time cloning

---

Transfer Family

FTP on top of S3 or EFS

---

AWS Storage Gateway

- hybrid cloud (data is both on-prem and in AWS)
  - expose S3 data for on-prem apps
- can also use Amazon physical Storage Gateway appliance
- Block (EBS, EC2 Instance Store)
- File (EFS, FSx)
- Object (S3, Glacier)

Types:

- S3 File Gateway
  - connect on-prem app to S3 bucket
  - not Glacier (lifecycle policy to it)
  - On-Prem App <- NFS or SMB -> S3 File Gateway <-> HTTPS <-> S3
  - most-recent data is cached on the Gateway

- FSx File Gateway
  - deprecated

- Volume Gateway
  - block storage using iSCSI protocol
  - backed by EBS snapshots, can help restore on-prem data
  - two types of volume gateways:
    - cached volumes (low latency access to most recent data)
    - stored volumes (entire data set is on-prem, asynchronous backup to S3)

- Tape Gateway
  - companies using a physical tape library
  - virtual tape library (VTL) backed by S3 and Glacier
  - back up data using existing tape-based processes (iSCSI interface)

---

Data Sync

- move large data sets between:
  - AWS <-> AWS (diff storage services)
  - On-Prem (with Agent) <-> AWS
- AWS syncs to:
  - S3
  - EFS
  - FSx
  - !!! no EBS
- scheduled - hourly, daily, weekly
- can keep file permissions and metadata (NFS POSIX, SMB ACLs)
