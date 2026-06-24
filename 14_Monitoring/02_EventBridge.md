# AWS EventBridge

Can:

- schedule cron
- event rules to react to events happening in AWS services
- events can be archived
- archived events can be replayed

Events are in a JSON format. They can use a Schema Registry to define the structure of the events. The Registry allows for your code to 'know' the structure of the events at compile time.

Event Bus

- default event bus: receives events from AWS services
- custom event bus: receives events from your applications or SaaS applications
- partner event bus: receives events from SaaS applications

Other AWS accounts can send events to your custom event bus.

Event Rules

- match events and route them to targets

API Destinations

- allows you to route events to any HTTP endpoint
- It supports built-in basic auth, OAuth, or API keys.

EventBridge Pipes

- allows you to connect event sources to targets without writing code
- One-to-One (Point-to-Point).
- Glues a single dedicated source straight to a single dedicated target.

1. Source (Required): Where the data comes from
2. Filter (Optional): Drops messages you don't care about right at the source using JSON event patterns. You are never charged for data that fails the filter.
3. Enrich (Optional): Enhances the message. If your SQS queue message only contains an ID like {"customer_id": 123}, the enrichment step can automatically trigger a Lambda function or an API Gateway call to pull the customer's full profile and append it to the message.
4. Target (Required): The final destination. It dumps the clean, enriched payload directly into services like Step Functions, an EventBridge Event Bus, an SNS Topic, or another SQS queue.
