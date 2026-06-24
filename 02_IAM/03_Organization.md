# AWS Organizations

- manage multiple AWS accounts centrally
- consolidate billing
- apply policies across accounts
- take advantage of volume discounts
- shared reserve instances and savings plans
- can tag resources across accounts for cost allocation

Organizational Units (OUs)

- Root OU
  - has Management Account (payer account)
  - sub-OUs
    - can contain accounts or other OUs

Service Control Policies (SCPs)

- set permission guardrails for accounts in your organization
- applied to OUs or accounts

The Root User is NOT Immune: This is a classic trap. Unlike IAM policies (which cannot restrict the Root user of an account), SCPs DO restrict the Root user of a member account.

![SCP Hierarchy](./pic/org_scp_heirarchy.png)
