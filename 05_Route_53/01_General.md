# Route 53

Highly available, scalable, fully managed DNS

Authorative -  can update DNS records for your domain

The only service that offers 100% avalaibility SLA

Has Public and Private Hosted Zones

---

ALIAS

- points a domain to AWS resources (ELB, CloudFront, S3, etc)
- no extra cost for DNS queries
- CANNOT target EC2 DNS name

---

Routing Policies

how Route 53 responds to DNS queries

- Simple
  - route to a single resource
  - can have multiple values (if so - a random one is picked by the CLIENT)
  - NO Health Checks

- Weighted
  - route to multiple resources based on assigned weights

- Failover
  - route to a primary resource, failover to a secondary resource if primary is unavailable

- Latency-based
  - route to the resource with the lowest latency for the user
  - latency based on traffic between Users and AWS region (region entered when creating record)
  - can be combined with health checks

- Geolocation
  - cares about who the user is
  - route based on the geographic location of the user

- Multi-value answer
  - return multiple IP addresses for DNS queries, can be used for simple load balancing and health checks
  - client chooses which IP to use (client side load balancing)

- Geoproximity (Traffic Flow only)
  - cares about how far away the user is
  - route based on the geographic location of resources and users, can shift traffic from one resource to another
  - circles

---

Health Checks

- only for PUBLIC facing resources

Monitors:

- endpoint health (HTTP, HTTPS, TCP)
  - 15 global health checkers
  - every 10-30 seconds
  - healthy on 2XX/3XX response
  - can check specific string in response
- other Health Checks (calculated health checks)
  - OR / AND / NOT of other health checks
  - up to 256, specify how many must be healthy
  - used for performing maintenance on endpoints without causing all healthchecks to fail
- CloudWatch Alarms (throttles of DynamoDB, alarms on RDS, custom metrics)
  - as only public resources can be checked alarms can be set for private resources
