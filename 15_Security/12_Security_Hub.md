# Security Hub

WS Security Hub is your Security Command Center. While other services (like GuardDuty or Inspector) find specific problems, Security Hub pulls all those findings into a single dashboard so you can see your "Security Posture" across your entire AWS organization.

For the SAA-C03, think of it as the Aggregator and Compliance Checker.

---

The Three Main Jobs of Security Hub

1. Aggregation (The "Single Pane of Glass")
  - It collects findings from other AWS services and 3rd-party partners. It "normalizes" them so they all look the same, making it easier to read.

2. Automated Compliance Checks:
  - It constantly checks your resources against industry standards (like CIS Foundations, PCI DSS, or AWS Foundational Security Best Practices).

3. Prioritization
  -  It gives every finding a severity score (Low, Medium, High, Critical) so you know exactly what to fix first.

---

Automated Remediation

The Flow: Security Hub finds a "Critical" issue $\rightarrow$ It sends an event to EventBridge $\rightarrow$ EventBridge triggers a Lambda function $\rightarrow$ Lambda automatically fixes the issue (e.g., closing an open security group).

---

Multi-Account: It is best used with AWS Organizations. You can designate a "Delegated Administrator" account to see the security status of all your sub-accounts in one place.

Regional Service: Security Hub is a regional service. You must enable it in each region, but you can use Cross-Region Aggregation to see everything in one "Home Region."

---

Trigger Words:

- "Centrally manage security alerts from multiple AWS accounts"
- "Check if the architecture complies with PCI DSS or CIS benchmarks"
- "A unified view of security findings from GuardDuty, Macie, and Inspector"
- "Automate response to security findings using Lambda" $\rightarrow$ Security Hub + EventBridge.