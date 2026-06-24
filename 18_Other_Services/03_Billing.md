# Billing

## AWS Cost Explorer

The dashboard

- visualize, understand, and manage AWS costs and usage over time
- can create custom reports
- choose an optimal savings plan
- 12 months historical data
- can forecast future costs (up to 3 months)

## AWS Budgets

Tracking, Alerting, and Acting

3 types of budgets:

- Cost Budgets: The most common. "Don't spend more than $1,000 this month."
- Usage Budgets: Tracks specific metrics. "Don't use more than 1,000 Instance Hours for m5.large instances."
- Reservation/Savings Plan Budgets: Tracks if you are actually using the Reserved Instances (RIs) you paid for. If your Utilization drops below 80%, it sends an alert so you don't waste the pre-paid capacity.

Trigger an alarm based on:

- Actual: "Alert me when I have already spent 80% ($800) of my budget." (Reactive)
- Forecasted: "Alert me when AWS predicts that I will hit 100% of my budget by the end of the month based on my current spending speed." (Proactive)

AWS Budget Actions

- When a budget threshold is breached, you can automatically trigger actions to help control costs.
- IAM Policies: Automatically attach a "Deny All" policy to a user or group so they can't launch new resources.
- Service Control Policies (SCPs): Apply a restriction at the AWS Organization level (e.g., "Deny ec2:RunInstances").
- Target Resources: Automatically Stop specific EC2 or RDS instances.

## Compute Optimizer

uses Machine Learning (ML) to tell you 

- if you are wasting money on oversized resources 
- or risking crashes on undersized ones.

Covers:

- EC2 Instances
- Auto Scaling Groups
- EBS
- Lambda
- ECS on Fargate
- RDS Instances

## Cost Anomaly Detection

Cost Anomaly Detection tells you if your spending looks "weird" compared to your history, even if you are still under budget.

The Baseline: It looks at your past 10–90 days of data to understand what "normal" looks like.

The Alert: When it sees a sudden jump (e.g., a developer accidentally left an expensive p4d.24xlarge instance running over the weekend), it sends an alert immediately.
