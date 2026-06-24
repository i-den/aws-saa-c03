# Elastic Load Balancing (ELB)

- expose a single point of access (DNS) to your instances
- ssl termination
- enforce stickiness (using cookies to bind a user to a specific instance)

## Types

### Classic Load Balancer (CLB, 2009)

- HTTP, HTTPS, TCP, SSL

### Application Load Balancer (ALB, 2016)

level 7 (application layer)

- HTTP, HTTPS, WebSocket

Target Groups:

- EC2 instances (auto scaling groups)
- ECS tasks
- Lambda fn
- IP addresses (private, on-prem)

Security groups can refer to other security groups, i.e. EC2 instances can allow traffic only from the ALB security group

Termination - IP is set as a Header (X-Forwarded-For) and passed to the target

### Network Load Balancer (NLB, 2017)

level 4 (transport layer)

- TCP, TLS, UDP
- millions of requests per second
- only one static IP per AZ, supports Elastic IPs

### Gateway Load Balancer (GLB, 2020)

- level 3 (network layer)
- Geneve protocol (6081)
- firewalls, intrusion detection and prevention systems, deep packet inspection systems, analytics appliances

The Gateway Load Balancer (GWLB) is a bit of an outlier. While the ALB and NLB are designed to get traffic to your application, the GWLB is designed to get traffic through a security appliance (like a 3rd-party firewall) before it reaches your application.

Think of it as the "Security Checkpoint" for your network.

The Core Use Case: The "Bump-in-the-Wire"

If you buy a high-end firewall from a vendor (like Palo Alto, Check Point, or Cisco) and want to run it on EC2, you face a problem: How do you scale those firewalls and ensure if one crashes, your whole network doesn't go down?

GWLB solves this by:

- Acting as a single entry/exit point for all network traffic.
- Spreading that traffic across a fleet of virtual appliances (firewalls, IDS/IPS, etc.).
- Transparently passing the traffic through the appliance and then sending it on to its original destination.

Cross-Zone Load Balancing

- Enabled by default on ALB and CLB
- distributes traffic evenly across all registered instances in all enabled AZs

- Disabled -> distributes traffic only to the instances in the same AZ as the load balancer node

![Cross-Zone Load Balancing](../03_EC2/pic/ec2_elb_cross_zone_lb.png)

---

Connection Draining / Deregistration Delay

- allows existing connections to an instance to continue while preventing new connections
- default: 300 seconds

## Auto Scaling Groups (ASG)

free, pay for underlying instances only

- scale out (++ instances) to match increased load
- scale in (-- instances) to reduce costs during low demand
- define min and max number of instances
- can be attached to ELB/ALB/NLB

- EC2 Status Checks (Default): By default, the ASG only monitors the EC2 instance state (running, stopped, etc.). If your web server crashes but the EC2 instance is still "running," ASG will not replace it.
- ELB Health Checks (Optional): You must manually enable this. If the Load Balancer says the instance is "unhealthy" (e.g., 404 or 500 errors), the ASG will terminate and replace it.
- Health Check Grace Period: The time ASG waits before checking a new instance. (300 seconds)

Launch Configurations (LC) / Launch Templates (LT)

possible to scale out due to CloudWatch alarms (CPU, Network, etc.)

Scaling Policies:

### Dynamic Scaling
  
Target Tracking Scaling (e.g. keep avg. CPU at 50%)
  - Keep the average CPU at 50%." AWS handles all the math and automatically adds or removes instances to stay at that number.

Step Scaling (e.g. add 2 instances if CPU > 70%)
  - Step scaling allows you to respond with different "intensities" based on how bad the situation is.
    - If CPU is > 50% $\rightarrow$ Add 1 instance
    - If CPU is > 80% $\rightarrow$ Add 3 instances.
    - If CPU is > 95% $\rightarrow$ Add 10 instances.

Schedule Scaling (e.g. add 2 instances at 8am every weekday)
  - This is used when you know exactly when traffic will hit.
    - Every Friday at 5:00 PM, set desired capacity to 20.

Predictive Scaling (machine learning to predict future traffic)
  - ML-powered version of scaling.
    - AWS looks at your last 14 days of traffic patterns. It notices that every morning at 9:00 AM, traffic spikes. It automatically schedules a scale-out for tomorrow at 8:45 AM.

In Auto Scaling, the following statements are correct regarding the cooldown period:

- It ensures that the Auto Scaling group does not launch or terminate additional EC2 instances before the previous scaling activity takes effect.
- Its default value is 300 seconds.
- It is a configurable setting for your Auto Scaling group.

The cooldown period is a configurable setting for your Auto Scaling group that helps to ensure that it doesn’t launch or terminate additional instances before the previous scaling activity takes effect. After the Auto Scaling group dynamically scales using a simple scaling policy, it waits for the cooldown period to complete before resuming scaling activities.

Termination Policy:

1. Find the AZ with the most instances.
2. Find instances with the oldest Launch Configuration/Template.
3. Find the instance closest to the next billing hour (historically important, still a factor).
4. If all else is equal, pick a random instance in that AZ.

Cooldowns and Warmups:

- Default Cooldown (300 seconds): 
  - After a scaling activity (launching or terminating), the ASG "pauses" for 5 minutes before it allows another Simple Scaling action. This prevents "flapping" (rapidly adding and removing instances).

- Default Instance Warmup:
  - Used in Target Tracking and Step Scaling. It prevents an instance from being counted toward aggregated CloudWatch metrics until it is fully ready.