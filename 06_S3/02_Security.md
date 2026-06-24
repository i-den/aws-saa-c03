# S3 Security

User-Based

- IAM Policies
  - which API calls should be allowed to which IAM user
  - Centrally manage permissions for 100 users across 50 buckets

- Resource-Based Policies
  - Bucket Policies
    - allows cross-account access
    - If you need to grant access to a user in Account B to a bucket in Account A, you MUST use a Bucket Policy. IAM policies alone cannot grant cross-account access.
    - Grant access to a bucket to an external AWS account
    - Restrict access to S3 so it can only be reached from a specific VPC

  - Object Access Control Lists (ACLs)
    - fine-grained (can be disabled)
  - Bucket ACLs
    - less common (can be disabled)

S3 Gateway Endpoints / Gateway Endpoint Policy

- private connection between VPC and S3
- Use Case: "I want to make sure that anyone using this specific VPC Gateway can only talk to our Production Bucket and is blocked from talking to their Personal S3 Buckets."
- Prevent employees from uploading company data to their private S3 buckets

---

Bucket Policies

can be used for:

- grant public access to a bucket or objects
- force objects to be encrypted at upload
- grant cross-account access

JSON based

- Resources: buckets and objects
- Effect: Allow / Deny
- Actions: S3 API calls (s3:GetObject, s3:PutObject, etc)
- Principals: Account / User that the policy applies to

---

Encryption

Server-Side Encryption (SSE)

- SSE-S3
  - enabled by default
  - AWS managed
  - AES-256 encryption (in headers: x-amz-server-side-encryption: AES256)

- SSE-KMS
  - use AWS KMS to manage keys
  - user control + audit of key usage
  - header: x-amz-server-side-encryption: aws:kms
  - API calls to AWS KMS count towards KMS quotas

- SSE-C
  - use AWS S3, but provide your own keys
  - HTTPS with key provided in header
  - clients must encrypt/decrypt data themselves

Client-Side Encryption

- HTTPS only
- encrypt data before sending to S3

---

MFA Delete

- must have versioning enabled
- use multi-factor authentication (MFA) to protect against accidental deletions
- device generates time-based code

Required for:

- permanently deleting an object version
- suspending versioning on a bucket

Not required for:

- enabling versioning
- listing delete markers

---

Access logs

- log all access requests to a bucket (bucket must be in the same region)

---

Pre-Signed URLs

- 1 minute to 12 hours
- pre-signed URL inherits permissions of the creator

---

S3 Glacier Lock

- write once, read many (WORM) model
- once locked, cannot be deleted or modified for a fixed amount of time
- compliance requirements

S3 Object Lock

- enable versioning
- block an object version from being deleted or overwritten for a fixed amount of time or indefinitely
- retention modes:
  - Governance Mode
    - users with special permissions can alter or remove retention settings
  - Compliance Mode
    - only way to remove is to wait until retention period expires
- legal holds
  - protect indefinitely until removed
  - can be placed and removed by an IAM user with special permissions

---

S3 Access Points

Access points are named network endpoints that are attached to buckets that you can use to perform S3 object operations, such as GetObject and PutObject

- manage access to shared data sets in S3
- grant R/W to a specific prefix in a bucket
- Scale access policies for large shared datasets
- Use file data stored in FSx with applications and services that work with S3
- Restrict access to VPC and specific account IDs

S3 Object Lambda Access Points

- use Lambda to process data before it is retrieved from S3
