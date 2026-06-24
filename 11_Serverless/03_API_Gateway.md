# API Gateway

Authentication & Authorization: It can validate incoming requests on its own using Cognito, IAM policies, or custom Lambda Authorizers before passing traffic forward.

Throttling & Usage Plans: You can give customers an "API Key" and limit them to, say, 100 requests per minute. If they go over, API Gateway instantly drops the traffic with a 429 Too Many Requests error, saving your backend from crashing.  

Request & Response Mapping: It can transform data on the fly. It can take a messy JSON payload from a mobile app and rewrite it into a clean format that your backend expects.

29-Second Hard Timeout: A critical exam detail: API Gateway will kill any connection that takes longer than 29 seconds. If you have long-running batch jobs, API Gateway cannot be used synchronously.

---

API Gateway vs. Application Load Balancer

- The Architecture Divide: ALB is built for traditional, server-based infrastructure (EC2, ECS containers) living inside a VPC. API Gateway is built primarily for Serverless architectures (Lambda, DynamoDB) and can exist outside your VPC.
- Routing Logic: ALB routes traffic based strictly on Paths (e.g., /images goes to Server Pool A, /login goes to Server Pool B). API Gateway routes traffic based on HTTP Methods (e.g., a GET request goes to a "Read Lambda", while a POST request goes to a "Write Lambda").
- Features: ALB does not do request transformation, API keys, or usage tracking. If you want throttling on an ALB, you have to add AWS WAF. API Gateway has throttling built-in.

API Gateway vs. Amazon CloudFront

- Static vs. Dynamic: CloudFront is a Content Delivery Network (CDN) built to cache and deliver static files (images, videos, HTML) at edge locations close to users. API Gateway handles dynamic application logic and API calls.  
- The Synergy: They aren't always enemies! In fact, API Gateway has an option called an Edge-Optimized Endpoint, which automatically deploys a hidden CloudFront distribution in front of your API to lower latency for global users.

---

Endpoint Types

Edge Optimized

- requests routed through CloudFront Edge locations
- API Gateway still lives in a specific region

Regional

- for clients in the same region as the API
- can be used with CloudFront for custom caching and WAF

Edge-Optimized Endpoints (The "Managed" Global way)

- How it works: Requests from users go to the nearest CloudFront Edge Location. From there, the request travels over the high-speed AWS Global Network to the specific region where your API Gateway lives.

Private

- accessible only within a VPC using VPC endpoints

---

Security

User Authentication

- IAM Roles and Policies
- Cognito User Pools
- custom authorizers (Lambdas)

Custom Domain Names HTTPS (with AWS Certificate Manager)

---

API Gateway throttling

---

Gateway vs ELB

The Call Chain: Who talks to whom?

1. User/Client: Sends an HTTP request to the API Gateway URL.
2. API Gateway: Performs "Gateway tasks" (Authentication, Throttling, Caching).
3. VPC Link: A secure "bridge" that allows API Gateway to enter your private network.
4. Load Balancer (ALB): Receives the traffic from API Gateway and distributes it to the backend.
5. Backend (EC2/ECS/Lambda): Processes the request and sends the response back up the chain.
