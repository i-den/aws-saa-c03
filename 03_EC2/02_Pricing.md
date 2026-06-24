# EC2 Pricing

## On-Demand Instances

- Pay for compute capacity by the hour or second (minimum of 60 seconds) with no long-term commitments.
- You have full control over the instance's lifecycle—you decide when to launch, stop, hibernate, start, reboot, or terminate it.

- use On-Demand Instances for applications with short-term, irregular workloads that cannot be interrupted

## Reserved Instances

- Commit to a specific instance configuration for a term of 1 or 3 years:
  - Instance Type
  - Region
  - Tenancy ( shared (default) or single-tenant (dedicated) hardware)
  - Platform (Linux, Windows..)

- Payment Options:
  - All Upfront
  - Partial Upfront
  - No Upfront

| Feature	| Standard RI	| Convertible RI
| --- | --- | --- |
| Max Discount	| Highest (~72% vs On-Demand).	| Lower (~66% vs On-Demand).
| Flexibility	| No changes allowed after purchase.	| Can exchange for different instance types, OS, or tenancies.
Marketplace | Can be sold on the Reserved Instance Marketplace if no longer needed.	| Cannot be sold on the Reserved Instance Marketplace.

## Savings Plans

- Commit to a consistent amount of usage, in USD per hour, for a term of 1 or 3 years

## Spot Instances

- Bid for unused EC2 capacity at potentially lower prices.
- Spot Instances run until you terminate them, capacity is no longer available, or your Amazon EC2 Amazon EC2 Auto Scaling group terminates them during scale in

- recommended for stateless, fault-tolerant, flexible applications
- Spot Instances work well for big data, containerized workloads, CI/CD, stateless web servers, high performance computing (HPC), and rendering workloads

## Dedicated Hosts

- Physical servers dedicated for your use, allowing you to use your existing server-bound software licenses.
- provide comprehensive Bring Your Own License (BYOL) support

## On-Demand Capacity Reservations

- Reserve compute capacity for your EC2 instances in a specific AZ for any duration of time.

## Per-second billing

- Billed by the second for instances that run for less than a minute, with a minimum of 60 seconds.

---

Charge

Only on Running state and preparing to hibernate with a stopping state

EBS volumes

IP addresses

