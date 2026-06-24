# Lambda

Limits

- memory: 128 MB -> 10 GB
- timeout: 900 sec (15 min)
- disk in /tmp -> 512 MB -> 10 GB
- up to 1000 concurrent executions (all Lambdas in account, can be increased by request)
- max deployment size: 50 MB zipped, 250 MB unzipped
- size of env vars: 4 KB

Retry

- for errors (429, 5xx): retry for up to 6 hours with exponential backoff

Start

- cold start: can take from a few 100 ms to a few seconds
- provisioned concurrency: keeps functions initialized and hyper-ready to respond in double-digit milliseconds
- snapstart: save (Java, Python, .NOT) initialized state to improve cold start times (snapshot of memory and disk)

Edge

- CloudFront functions
  - client request/response manipulation at the edge
  - lightweight functions to customize content that CloudFront delivers
  - millions of requests

- Lambda@Edge
  - client request/response + origin request/response manipulation at the edge
  - run functions closer to users of your application

VPC

- creates elastic network interface (ENI) in your VPC subnet
- requires VPC if using RDS proxy (RDX proxy is private)

Lambda can be used from RDS events for CDC

Lambda URLs

Lambda Function URLs are a simpler, cheaper alternative to using API Gateway or an ALB when you just need a public HTTPS endpoint for a single Lambda function.

- IAM Auth
- No Auth

---

lambda container image support

- 10 GB images

Lambda container image support is the bridge between the Serverless world and the Container world.

Usually, you upload your Lambda code as a .zip file. But if your application is too big or you want to use specific Docker tools, you can package your Lambda as a container image (up to 10 GB) and push it to Amazon ECR

---

Auth

lambda exec role (what the function can do)

- The Execution Role is an IAM Role that you attach to your Lambda function. It determines what other AWS resources the function is allowed to interact with once it starts running.

Resource based policy (who can invoke the function)

- sometimes called a Function Policy is attached directly to the Lambda function itself. It defines which principals (services or other accounts) have permission to invoke (trigger) the function

