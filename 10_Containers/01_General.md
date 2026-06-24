# Containers

Amazon Elastic Container Service (ECS)

AWS Docker management

Launch Docker container on AWS = launch ECS Task on ECS Cluster

Launch Types:

- EC2 Launch Type
  - you manage the underlying EC2 instances (ECS Container Instances)
  - you have to provision, scale, and manage the cluster capacity
  - you can use Auto Scaling Groups to help with scaling
  - you can SSH into the EC2 instances
  - EC2 runs the ECS Agent to manage the containers
  - AWS starts/stops containers

- Fargate Launch Type
  - serverless, AWS manages the underlying infrastructure
  - you don't manage EC2 instances
  - you can't SSH into the underlying instances
  - AWS starts/stops containers and manages scaling
  - to scale - increase number of tasks

Roles

- ECS Task Role
  - allows containers to securely access AWS services
- ECS Instance Role
  - used by the ECS agent
  - makes API calls to ECS service

Load Balancing

- ALB
- NLB
  - only for high throughput, low latency use cases

Storage

S3 cannot be mounted as FS in ECS

- EFS
  - tasks running in any AZ will share the data

---

ECS Auto Scaling

automatically increase/decrease the desired count of ECS tasks

AWS Application Auto Scaling, scales on:

- CPU Utilization
- Memory Utilization
- ALB Request Count per Target

Target tracking (scale based on target value for a specific CloudWatch metric)

Step scaling - scale based on CloudWatch alarms

Scheduled scaling - scale based on specific date/time

---

Amazon Elastic Kubernetes Service (EKS)

AWS Managed Kubernetes service

---

AWS Fargate

---

Amazon ECR

---

Amazon EKS

Managed Node Groups

- creates and manages EC2 instances for you
- nodes are part of ASG managed by EKS
- supports on-demand and spot instances

Self-Managed Nodes

- you create and manage EC2 instances
- nodes created by you, registered to EKS cluster, managed by ASG
- can use Amazon EKS optimized AMI
- supports on-demand and spot instances

Fargate Mode

- no nodes managed

Storage

- EBS, EFS, FSx Lustre, NetApp ONTAP
- uses container storage interface

---

Auth

IAM Roles for Service Accounts (IRSA), which is the gold standard for security when running applications on Amazon EKS (Elastic Kubernetes Service).

- The "Old Way" (Node Instance Roles)
In the past, if a single Pod (a container) in your EKS cluster needed to access an S3 bucket, you had to attach an IAM Role to the EC2 Worker Node itself.
- The Problem: Every other Pod running on that same node inherited those same permissions.

- IRSA allows you to attach an IAM Role directly to a Kubernetes Service Account.
- The Benefit: Only the specific Pod using that Service Account gets the AWS permissions. Other Pods on the same node have zero access.

EKS Pod Identity

If IRSA was the first generation of "Least Privilege" for Kubernetes, Pod Identity is the simplified, streamlined second generation.

With the IRSA (Old Way), you had to create a unique OIDC Identity Provider in IAM for every single EKS cluster. This made reusing IAM roles across multiple clusters a nightmare because each role's "Trust Policy" had to explicitly list every cluster's OIDC URL.

- EKS Pod Identity (New Way) completely removes the OIDC requirement.
- The Trust Policy: You just trust a single service principal: pods.eks.amazonaws.com.
- The Scalability: One IAM role can now be used across 100 clusters without ever touching the IAM Trust Policy again.

---

Scaling 

eks cluster autoscaler + cluster metric  server

- Node-Group centric. It adds more of the same instance type to an existing group.
- Slower. Takes 1–2 minutes to scale because it has to talk to the AWS Auto Scaling Group (ASG).
- Rigid. If your node group is m5.large, it only adds m5.large.

(Managed Node Groups, Auto Scaling Groups)

Karpenter

- Workload-centric. It looks at exactly what the Pod needs and picks the perfect instance.
- Faster. Takes 10–15 seconds because it bypasses ASGs and talks directly to the EC2 Fleet API.
- It can pick a c5.xlarge for one Pod and a t3.medium for another simultaneously.
- 

---

AWS App Runner

---


