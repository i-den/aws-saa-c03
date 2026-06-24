# CloudFront

- CDN (Content Delivery Network), caches content at edge locations globally to reduce latency.
- Distributes content via a network of edge locations worldwide.
- DDoS protection through AWS Shield Standard / AWS WAF integration.

CloudFront price classes (All, 200, 100) allow you to balance cost and performance by limiting the number of edge locations used to serve content

---

Origins

S3 Buckets

- distributed files, cached at edge locations
- security with CloudFront Origin Access Control
- can be used as ingress - to upload files to S3 via CloudFront

Custom Origins

- application load balancers
- web servers (EC2, on-premises, etc)

Invalidations

- remove cached objects from edge locations
- all files (*) or specific files (/images/*)

---

Global Accelerator

- works with
  - ALB, NLB, EC2 instances, Elastic IPs

---

Signed Urls

How it works: Your application generates a unique link for one specific file (e.g., https://cdn.com/report.pdf?Signature=...).

The "Pass": It's like a one-time movie ticket. It gets you into one specific show at one specific time.

- You want to use an RTMP distribution. Signed cookies aren’t supported for RTMP distributions.
- You want to restrict access to individual files, for example, an installation download for your application.

Signed Cookies

A Signed Cookie is a piece of data sent in an HTTP header that the user's browser stores.

How it works: Your application validates the user (e.g., they log in) and then sends a Set-Cookie header. The browser automatically attaches this "ID badge" to every future request it makes to your CloudFront domain.

The "Pass": It’s like a backstage pass or a membership card. Once you have it in your wallet (browser), you can enter any room (access any file) that the card allows.

- You want to provide access to multiple restricted files, for example, all of the files for a video in HLS format or all of the files in the subscribers’ area of a website.
- You don’t want to change your current URLs.

Uses:

- Multiple Files: A subscriber-only area with 100 different images or a folder of documents.
- Clean URLs: You don't want your URLs to look messy with long signature strings.


Match Viewer

- matches requested HTTP or HTTPS

Field-Level Encryption only allows you to securely upload user-submitted sensitive information to your web servers

- CloudFront uses a Public Key that you provide to encrypt only the specific field (e.g., card_number) the moment it hits the Edge.


Origin Access Control (OAC)

- Enable OAC in the CloudFront console.
- Update the S3 Bucket Policy. You must explicitly grant the s3:GetObject (and s3:PutObject if needed) permission to the CloudFront Service Principal.

- restricts access to S3 buckets so that only CloudFront can access them
- more secure than Origin Access Identity (OAI) because it uses AWS Signature Version 4

Enforce CloudFront Features: You want to make sure users can't bypass your WAF rules or Geo-restrictions by going directly to the S3 bucket URL.

