# EC2

## Concepts

Instances

- Virtual servers in the cloud that run applications.

AMI (Amazon Machine Image)

- Preconfigured templates for your instances that package the components you need for your server (including the operating system and additional software)

Instance types

- Various configurations of CPU, memory, storage, networking capacity, and graphics hardware for your instances

Amazon EBS volumes

- Persistent block storage that can be attached to your instances for data storage

Instance store volumes

- Temporary block storage that is physically attached to the host computer and is deleted when you stop, hibernate, or terminate your instance

Key pairs

- Secure login credentials for your instances, consisting of a public key and a private key

Security groups

- Virtual firewalls that control inbound and outbound traffic to your instances

## Instance Types

[AWS Docs](https://aws.amazon.com/ec2/instance-types/)

![EC2 Instance Types](pic/ec2_instance_types.png)

- General purpose
- Compute optimized
- Memory optimized
- Storage optimized
- Accelerated computing
- High-performance computing (Nitro-based instances)

## Compute Optimizer

Can analyze your EC2 instances and provide recommendations to help you choose optimal AWS resources for your workloads to reduce costs and improve performance.

## Automatic Recovery

Automatic recovery is a feature that helps to recover your instance if it becomes impaired due to an underlying hardware failure or a problem that requires AWS involvement to repair.

Configuration options - Two mechanisms can be configured to support automatic instance recovery:

- Simplified automatic recovery: Enabled by default on supported instances.
- CloudWatch action based recovery: Requires manual configuration on supported instances.

Preserved elements:

- Instance ID
- Public, private, and Elastic IP addresses
- Instance metadata
- Placement group
- Attached EBS volumes
- Availability Zone

Lost elements:

- Data stored in volatile memory (RAM)
- Data stored on instance store volumes (applicable to CloudWatch action based recovery only)
- Operating system uptime resets to zero
