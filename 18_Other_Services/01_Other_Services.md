# Other AWS Services

## CloudFormation

- relative to Terraform
- deploying and managing infrastructure as code
- each resource is tagged (can monitor billing by tag)
- can have savings strategy (delete at some time, recreate it at another)
- creates diagrams

Service Role

- IAM Role that CloudFormation assumes to create resources on your behalf
- User must have iam:PassRole permission to pass the role to CloudFormation

## Simple Email Service (SES)

## Amazon Pinpoint

- scalable outbound and inbound marketing communications
- supports
  - email
  - SMS
  - push notifications
  - voice messages

- next-level SNS & SES

## System Manager

- SSM Session Manager
  - no SSH access, bastion hosts, or SSH keys needed
  - port 22 closed
  - uses SSM Agent (installed by default on Amazon Linux AMI and some others)

- Run Command
  - can run scripts or commands on multiple instances at once

- Patch Manager
  - automate patching of OS and applications
  - can schedule maintenance windows

- Automation
  - automate common maintenance and deployment tasks (restart many instances, etc...)
  - has automation runbooks (predefined tasks)

- AppConfig
  - manage application configuration data
  - can deploy configuration changes without redeploying the application
  - Feature Flags: You can deploy a new feature to production but keep it "off." When the marketing team is ready, you flip the switch in AppConfig, and the feature appears instantly for users.

## AWS Outposts

- run AWS infrastructure on-premises
- server racks that come with
  - infra
  - services
  - apis & tool
- AWS will setup the hardware at your data center
- you are now responsible for the physical security

## AWS Batch

- fully managed service to run batch computing workloads
- batch job is a unit of work, starts and ends
- batch will dynamically launch EC2 instances (provision compute/memory)
- submit a batch job to a job queue
- batch jobs defined as Docker containers and run on ECS

vs Lambda

- time limit
- limited runtimes
- limited temporary storage
- serverless

Batch gives you:

- no time limit
- any runtime within Docker
- rely on EBS / instance store for disk space
- relies on EC2 for compute

## AppFlow

- fully managed integration service
- securely transfer data between SaaS applications and AWS services
- supports
  - Salesforce
  - ServiceNow
  - Slack
  - Google Analytics
  - S3, Redshift

## AWS Amplify

AWS Amplify is the "Fast-Track" for front-end web and mobile developers. If you are building a full-stack app (think a React, Vue, or Next.js app with a backend) and you don't want to spend days configuring VPCs, ALBs, and S3 buckets manually, Amplify does it for you.

Amplify is the go-to answer for hosting Next.js or Nuxt.js apps that require server-side logic (using Lambda@Edge or Lambda under the hood).

- helps you develop and deploy full-stack web and mobile applications

## AWS Instance Scheduler

- deployed through CloudFormation
- automate start and stop of services to reduce cost
- supports
  - EC2
  - EC2 auto-scaling groups
  - RDS instances
- schedules managed in dynamoDB

## Cost Management console

// todo
