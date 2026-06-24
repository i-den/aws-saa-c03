# Amazon Certificate Manager (ACM)

Provision, manage, and deploy SSL/TLS certificates for use with AWS services and internal connected resources.

- ACM is where you "store" and manage your SSL/TLS certificates.
- ACM handles automatic renewal for public certificates, so you don't have to worry about them expiring—provided your DNS validation is still in place.
- For Load Balancers, the certificate must be in the same region as the ALB.

Supports both Public and Private Certificates (free for Public)

Integration with:

- Elastic Load Balancing (ALB, NLB)
- CloudFront Distributions
- APIs on API Gateway

---

Importing Certificates Outside of ACM

- no automatic renewal, must import a new one before expiration
- ACM sends daily expiration events starting 45 days before expiration (can configure # of days)
- expiration events also in EventBridge
- If you want to use an ACM certificate with a CloudFront Distribution, the certificate MUST be created or imported in the us-east-1 (N. Virginia) Region. * If you request the certificate in any other region, CloudFront will not be able to see it or bind to it.

---

API Gateway integration, Types

- Edge-optimized (default)
  - for clients globally
  - CloudFront -> Gateway (in one Region)
  - TLS Certificate must be in the same region as CloudFront

- Regional
  - for clients in the same region
  - TLS Certificate must be imported on API Gateway in the same region
  
- Private
  - for clients in VPC using VPC Endpoint
  - use Resource Policy to allow access

---

SNI (Server Name Indication) — The Modern Way

- SNI is a TLS extension that allows the client (browser) to tell the server which domain it is trying to reach during the initial handshake.
- You can attach multiple separate certificates to a single Application Load Balancer (ALB) or Network Load Balancer (NLB) listener.

SAN (Subject Alternative Name) — The "All-in-One" Way

- Instead of multiple certificates, you have one certificate that lists multiple domain names inside it.

Setting up an SSL

The "Integrated" Way (AWS Certificate Manager + Load Balancer)