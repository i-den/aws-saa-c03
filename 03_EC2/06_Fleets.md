# Fleets

EC2 Fleet and Spot Fleet are designed to be a useful way to launch a fleet of tens, hundreds, or thousands of Amazon EC2 instances in a single operation. Each instance in a fleet is either configured by a launch template or a set of launch parameters that you configure manually at launch.

| Fleet Method | When to Use | Use case |
|---|---|---|
Amazon EC2 Auto Scaling | You need multiple instances with either a single configuration or a mixed configuration. <br> You want to automate the lifecycle management of your instances. | Create an Amazon EC2 Auto Scaling group that manages the lifecycle of your instances while maintaining the desired number of instances. Supports horizontal scaling (adding more instances) between specified minimum and maximum limits. |
EC2 Fleet | You need multiple instances with either a single configuration or a mixed configuration. <br> You want to self-manage your instance lifecycle. <br> If you don’t need auto scaling, we recommend that you use an instant type EC2 Fleet. | Create an instant fleet of both On-Demand Instances and Spot Instances in a single operation, with multiple launch specifications that vary by instance type, AMI, Availability Zone, or subnet. The Spot Instance allocation strategy defaults to lowest-price per unit, but we recommend changing it to price-capacity-optimized. |
Spot Fleet | We strongly discourage using Spot Fleet because it is based on a legacy API with no planned investment. <br> If you want to manage your instance lifecycle, rather use EC2 Fleet. <br> If you don't want to manage your instance lifecycle, rather use an Amazon EC2 Auto Scaling group. | Use Spot Fleet only if you need console support for a use case for when you would use EC2 Fleet. |
