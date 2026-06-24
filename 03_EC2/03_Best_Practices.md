# EC2 Best Practices

## Security

- Use Amazon Inspector to automatically discover and scan Amazon EC2 instances for software vulnerabilities and unintended network exposure. For more information
- Use AWS Security Hub controls to monitor your Amazon EC2 resources against security best practices and security standards

## Storage

- Understand the implications of the root volume type for data persistence, backup, and recovery
- Use separate Amazon EBS volumes for the operating system versus your data. Ensure that the volume with your data persists after instance termination
- Use the instance store available for your instance to store temporary data. Remember that the data stored in instance store is deleted when you stop, hibernate, or terminate your instance. If you use instance store for database storage, ensure that you have a cluster with a replication factor that ensures fault tolerance.
- Encrypt EBS volumes and snapshots

## Resource management

- Use instance metadata and custom resource tags to track and identify your AWS resources
- View your current limits for Amazon EC2. Plan to request any limit increases in advance of the time that you'll need them
- Use AWS Trusted Advisor to inspect your AWS environment, and then make recommendations when opportunities exist to save money, improve system availability and performance, or help close security gaps

## Backup and recovery

- Regularly back up your EBS volumes using Amazon EBS snapshots, and create an Amazon Machine Image (AMI) from your instance to save the configuration as a template for launching future instances
- Deploy critical components of your application across multiple Availability Zones, and replicate your data appropriately
- Design your applications to handle dynamic IP addressing when your instance restarts
