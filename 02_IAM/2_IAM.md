# IAM

[AWS Docs](https://docs.aws.amazon.com/iam/)

Global service

## Concepts

Root Account

- created when you first set up AWS
- has full access to all AWS services and resources
- privileged tasks should be performed using the root account
- AWS now provides a mechanism for organizations to perform privileged tasks using temporary credential

Users

- people within your organization
- can be grouped (0,..n groups)
- recommended to use User Federation instead of creating individual users in AWS IAM

Groups

- contain multiple users, not groups

Roles

- can be assumed by users, applications, or services
- used for cross-account access or service permissions
- when assumed, obtain all permissions assigned to the role and lose permissions of the original user

Policies

- define permissions
- can be managed (AWS) or customer managed
- attached to users, groups or roles

Conditions

- specify when a policy is in effect
  - Source IP
  - Requested Region
  - Resource Tag
  - Principal Organization ID

## IAM Permissions

Policy

- JSON document defining permissions
- attached to (users, groups, roles) or (aws resources)

```json
{
  "Version":"2012-10-17",       
  "Statement": [
    {
      "Sid": "FirstStatement",
      "Effect": "Allow",
      "Action": ["iam:ChangePassword"],
      "Resource": "*"
    },
    {
      "Sid": "SecondStatement",
      "Effect": "Allow",
      "Action": "s3:ListAllMyBuckets",
      "Resource": "*"
    },
    {
      "Sid": "ThirdStatement",
      "Effect": "Allow",
      "Action": [
        "s3:List*",
        "s3:Get*"
      ],
      "Resource": [
        "arn:aws:s3:::amzn-s3-demo-bucket-confidential-data",
        "arn:aws:s3:::amzn-s3-demo-bucket-confidential-data/*"
      ],
      "Condition": {"Bool": {"aws:MultiFactorAuthPresent": "true"}}
    }
  ]
}
```

## IAM Tools

IAM Credential Report (account-level)

- The credentials report lists all your IAM users in this account and the status of their various credentials

Last Access (user-level)

- shows the last time an IAM user accessed AWS services

## IAM Identity Center

Think of Identity Center as the "Enterprise Gateway" for humans. In the past, if you had 50 AWS accounts, you had to manage 50 sets of IAM users. Identity Center fixes this by centralizing everything.

- one login for all:
  - AWS accounts in AWS organizations

Identity Providers

- connect to external identity providers (Okta, Azure AD, etc.)

Fine-Grained Access

- permission sets define user permissions for each account
- Multi-Account Permissions
  - creates role when logged in to an account

Application Assignments

Attribute-Based Access Control (ABAC)

## Other

### Permission Boundary

- advanced feature for setting the maximum permissions a user or role can have

### Cross-Account Access Patterns

What: Methods to grant access between different AWS accounts
Why: Organizations often have multiple AWS accounts for isolation, billing, or compliance

Cross-account roles: Temporary access via AssumeRole (preferred, auditable)
Resource-based policies: Direct resource permissions (S3 buckets, KMS keys)
External ID: Additional security layer when third parties assume your roles
Trust policies: Define who can assume a role and under what conditions

### Advanced Policy Management

What: How AWS evaluates and applies multiple policies
Why: Complex environments have overlapping permissions that need clear precedence

Policy evaluation: Explicit Deny > Allow > Implicit Deny logic
Condition keys: Add context-based restrictions (time, IP, MFA required)
Identity-based vs Resource-based: Who has access vs what resources allow access
SCPs: Organization-level guardrails that override account permissions
Permission boundaries: Maximum permissions ceiling for users/roles

### Enterprise Scenarios

Multi-account design: Separate prod/dev/test, business units, compliance boundaries
Centralized IAM: Single identity source vs account-specific management
Compliance: Meeting regulatory requirements (SOX, HIPAA, PCI)
Break-glass: Emergency access procedures when normal access fails

## AWS Directory Service (Active Directory)

AWS Managed Microsoft AD

- users on AWS and on-prem
- create a fully managed, cloud-native Microsoft Active Directory (AD) in the AWS Cloud

AD Connector

- users on-prem
- proxy for redirecting directory requests to your on-premises Microsoft Active Directory without caching any information in the cloud

Simple AD

- basic AD features
- inexpensive directory option for small businesses and developers who need to quickly set up and test directory-aware workloads and AWS applications in the AWS Cloud
- cannot be joined to an on-premises AD

## Control Tower

- easy way to set up and govern a secure, multi-account AWS environment based on AWS best practices
- automates the setup of a landing zone

Guardrails

- pre-packaged governance rules for security, operations, and compliance
- Preventive guardrails: prevent actions that lead to policy violations
- Detective guardrails: detect and report policy violations

Think of an OU as a folder in a filing cabinet. Each folder contains multiple AWS accounts.

If AWS Organizations is the engine, Control Tower is the dashboard and steering wheel. It is a managed service that sets up a "Landing Zone" (a pre-configured, secure multi-account environment).

Drift is what happens when someone "breaks" your security baseline. Control Tower sets up a specific configuration (like a security policy), and if a user goes into the console and manually changes it, your environment has drifted from its intended state.

Notifications: When drift is detected, Control Tower sends an alert. It typically uses Amazon SNS to send an email or trigger a Lambda function for auto-remediation.

## TODOs

IAM Groups are for Account Organization. Imagine a "Marketing" group. You add five people to it. You attach a policy that allows them to view S3. If a sixth person joins the team, you just drop them in the group.

- Real-world vibe: This is about Humans and Onboarding.

IAM Roles are for Temporary Identity. A role is a "Hat." An EC2 instance, a Lambda function, or even a user from a different AWS account "puts on the hat" to gain permissions for a short time.

- Real-world vibe: This is about Services and Security boundaries.

---

IAM DB Authentication

- Application access to RDS/Aurora DBs.
- Temporary IAM Tokens (STS).
- 