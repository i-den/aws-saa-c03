# Amazon WAF

Works on L7 (HTTP/HTTPS)

If a NACL is the "Border Patrol" (checking passports/IPs) and a Security Group is the "Building Security" (checking which door/port you're allowed to enter), then AWS WAF is the "X-Ray Scanner" at the entrance.

It doesn't just look at where you are coming from; it looks at what is inside your luggage (your HTTP request). It opens up the packet to see if you are trying to sneak in a malicious database command (SQL Injection) or a nasty script (XSS).

Deployable on:

- ALB
- API Gateway
- CloudFront
- AppSync GraphQL APIs
- Cognito User Pools

WAF can:

- Protect against SQL injection or Cross-Site Scripting (XSS)"
- "Filter traffic based on custom HTTP headers"
- "Block requests from a specific country (Geo-blocking) for a web app"
- "Rate-limiting to prevent web-scraping or HTTP-flood DDoS"

WEB Access Control Lists (Web ACLs)

- set up to 10 000 IP addresses
- protect against SQL Inject, XSS
- size constraints
- geo-match (block countries)
- rate-based rules

Fixed IP with WAF and Load Balancer

Global Accelerator + [ALB + WAF + EC2]

---

Managed Rule Groups (The "Easy Button")

- Concept: You don’t have to write your own rules for everything. AWS (and Marketplace sellers) provide Managed Rule Groups.
- Common Groups: "Core rule set" (covers OWASP Top 10), "Known bad inputs," and "Amazon IP reputation list."
- Exam Tip: If a question asks for the "fastest way to protect against common web threats with minimal effort," the answer is AWS Managed Rules.

WCUs (Web ACL Capacity Units)

- Concept: You can’t add infinite rules to a Web ACL. Each rule "costs" a certain amount of WCUs based on its complexity.
- The Limit: Most Web ACLs have a default limit of 5,000 WCUs.
- Exam Tip: If a scenario mentions "exceeding rule limits" or "consolidating rules," they are talking about WCUs.

Logging & Monitoring (Crucial for Troubleshooting)

- Concept: You can log every request WAF inspects.
- Destinations: S3, CloudWatch Logs, or Kinesis Data Firehose.
- Exam Tip: If you need to "analyze why specific users are being blocked" or "keep a record of blocked IPs for compliance," you must Enable WAF Logging.

The "Bot Control" Feature
- Concept: A specialized rule set that identifies and blocks scrapers, scanners, and "bad" bots while allowing "good" bots (like Google Search).

---

WAF + CloudFront vs. WAF + ALB

Scenario: You have a CloudFront distribution in front of an ALB. Where do you put the WAF?

Answer: CloudFront. * Why? It blocks the attack at the Edge Location, before it even reaches your AWS infrastructure. This saves you money (you don't pay for the ALB to process the bad request) and reduces load on your servers.

---

Network Firewall

This is a high-performance, managed service that provides Layer 3–7 protection for your VPC.

What it does: It inspects traffic at the packet level. It can block specific domain names (e.g., allow github.com but block everything else), perform Intrusion Prevention (IPS), and filter traffic by protocol or port

Where it lives: You deploy it inside a specific VPC as an "endpoint."

Layer: Operates at Layer 3 & 4 (Network and Transport), but can also inspect up to Layer 7 for things like domain name filtering

What it blocks: It looks at IP addresses, ports, and protocols (TCP, UDP, ICMP). It can block non-web traffic like SSH, RDP, or database connections.

Unique Feature: Domain Filtering. It can prevent your EC2 instances from talking to unauthorized websites (e.g., "Allow *.amazon.com, block everything else"). This is a huge exam topic for "Data Exfiltration."
