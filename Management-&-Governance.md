## AWS Organizations

### What the Service is
AWS Organizations is a service that enables you to manage multiple AWS accounts as a single entity called an organization. It provides a unified management interface for creating, organizing, and managing these accounts. The service helps you streamline your account management, improve security, and control costs.

### Key Features

* **Consolidated Billing**: With AWS Organizations, you can consolidate billing across multiple AWS accounts, allowing you to aggregate and view the costs associated with all accounts in your organization.

* **Account Hierarchy**: You can create a hierarchical structure for your accounts, which can help you organize accounts into logical groupings for easier management.

* **Service Control Policies (SCPs)**: SCPs are used to set fine-grained permissions and access controls at the organization level. You can control which AWS services and features are accessible to member accounts, enhancing security and compliance.

* **Cross-Account Resource Sharing**: AWS Organizations allows you to share resources like Amazon S3 buckets, Amazon RDS databases, and Amazon Redshift clusters across accounts within your organization.

* **Consolidated and Custom Roles**: You can create custom roles and use consolidated billing to manage permissions and access controls across accounts.

* **Policy-Based Management**: Implement policies for cost controls, security, and compliance across your organization.

* **Organizational Units (OUs):** You can group accounts into OUs to better manage and apply policies to specific sets of accounts.

### Applications

* Multi-Account Management: Organizations are ideal for businesses with multiple AWS accounts that need to be managed centrally. It simplifies the process of provisioning, governing, and securing these accounts.

* Cost Management: Organizations provide consolidated billing, making it easier to track and manage expenses across all accounts. You can also apply cost management policies.

* Security and Compliance: Implement security policies using SCPs to restrict access to certain AWS services or actions, ensuring compliance and reducing the risk of unauthorized access.

* Resource Sharing: Share resources efficiently among accounts within the organization, which can be beneficial for development, testing, or production environments.

### Related Services

* **AWS Identity and Access Management (IAM)**: Used in conjunction with AWS Organizations to define fine-grained permissions and access controls.

* **AWS Billing and Cost Management**: Provides tools for managing costs, including consolidated billing.

* **Amazon S3 (for cross-account resource sharing)**: You can share S3 buckets across accounts within your organization.

* **AWS Control Tower**: A service that builds on AWS Organizations to help you set up a secure, compliant, multi-account environment.

### Pricing

AWS Organizations itself is a free service, there are no additional charges for creating and managing an organization.

***

## Trusted Advisor



***

## CloudWatch


***

## AWS Auto Scaling


***

## CloudTrail