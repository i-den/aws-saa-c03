# Elastic Beanstalk

- managing infra
- deploying code
- configure database, load balancers
- scaling concerns

Most apps have the same architecture: ALB + ASG

---

Components

- Application
  - logical container for environments, versions, and configurations
- Application Version
  - specific iteration of deployable code
- Environment
  - Tiers: Web Server (HTTP requests) or Worker (background processing)
  - multiple environments per application (dev, test, prod)

Single Instance / High Availability with Load Balancer
