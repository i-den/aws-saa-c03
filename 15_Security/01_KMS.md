# AWS KMS

Symetric Key

- single key for encryption and decryption
- never get access to the plain text key, must call KMS APIs
- This is what 99% of AWS services (S3, RDS, EBS) use for encryption-at-rest.

Asymmetric Key

- key pair: public (encrypt) and private key (decrypt)
- can export public key, private key never leaves KMS
- Used when you need to perform cryptographic operations outside of AWS or require digital signatures.

---

Types of KMS Keys:

- AWS Owned Keys (free)
  - Created and managed entirely by AWS for internal service use (like S3 default encryption). You cannot see them, track them in CloudTrail, or rotate them.
- AWS Managed Keys (free, "aws/some-service")
  - Free monthly fee (you only pay for API calls). Automatically created in your account when you encrypt a service for the first time without specifying a custom key (e.g., aws/s3 or aws/ebs).
- Customer Managed Keys ($1 per month + pay per API call)
  - You have total control over their key policies, aliases, and tags. You can enable automatic rotation, custom rotation windows, or rotate them manually on-demand.
  - The Decryption Rule: AWS KMS never deletes old backing keys. It preserves them forever so that old data can still be decrypted automatically without your application needing to track which key version was used.

Key Rotation

- AWS-managed keys automatic every 1 year
- Customer-managed keys can enable automatic rotation & on-demand
- Imported KMS keys: only manual rotation using alias

KMS Key Policies

- define permissions on KMS keys

Multi-Region Keys

- can create multi-region keys
- primary key in one region, replica keys in other regions
- encrypt in one region, decrypt in another region

S3 Replication with KMS

- source and destination buckets must use KMS keys in respective regions
- can use multi-region keys for replication (but thhey are treated as different keys in each region)

AMI Sharing with KMS

- share KMS Keys used to encrypt the AMI (DescribeKey, ReEncrypted, CreateGrant, Decrypt)
- Launch Permission for the target account
-
