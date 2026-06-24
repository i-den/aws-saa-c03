# Launch Template

Store instance launch parameters so that you don't have to specify them every time you launch an Amazon EC2 instance

## Restrictions and Considerations

Quotas

- Each AWS account can have up to a maximum of 5,000 launch templates per Region and up to 10,000 versions per launch template

Parameters are optional

- Launch template parameters are optional. However, you must ensure that your instance launch request includes all required parameters

Parameters not validated

- Launch template parameters are not fully validated when you create the launch template. If you specify incorrect values or use unsupported parameter combinations, instances will fail to launch using this launch template

Tags

- You can tag a launch template, but you can't tag a launch template version

Immutable

- Launch templates are immutable. To modify a launch template, you must create a new version of the launch template.

Version numbers

- Launch template versions are numbered in the order in which they are created. When you create a launch template version, you can't specify the version number yourself.
