### What it is

The AWS Shared Responsibility Model is a critical concept in understanding the security and compliance responsibilities of both Amazon Web Services (AWS) and its customers. It defines the division of security and compliance duties between AWS, the cloud service provider, and the customer, who uses AWS services to build and deploy their applications and infrastructure.

It's important to note that the specific security responsibilities can vary depending on the AWS service used and the deployment model (e.g., Infrastructure as a Service, Platform as a Service, or Software as a Service). Customers should be aware of the shared responsibility model and understand their specific responsibilities to ensure the security and compliance of their applications and data in the AWS cloud. AWS provides various tools and resources to help customers fulfill their responsibilities and maintain a secure and compliant environment.

In this model, security and compliance responsibilities are divided into AWS's responsibilities and Customer's responsibilities.

### AWS's Responsibilities

AWS takes responsibility for the security "of" the cloud infrastructure. This means AWS is accountable for protecting the underlying physical facilities, the global network, and the core cloud services they provide, including services like Amazon EC2 (Elastic Compute Cloud), Amazon S3 (Simple Storage Service), and Amazon RDS (Relational Database Service). AWS ensures the availability, integrity, and resilience of these services. Their responsibilities  include:

* **Physical Security**: AWS is responsible for securing the data centers, power, cooling, and physical access to the hardware.

* **Network Security**: AWS manages the infrastructure that underlies their services and ensures the network is secure, including firewalls, routers, and the isolation of customer data.

* **Hypervisor Security**: AWS is responsible for securing the virtualization layer that runs their services.

* **Storage Device Security**: AWS ensures the security of storage infrastructure, protecting against unauthorized access and data leakage.

* **Global Network and Edge Security**: AWS manages and secures the network connections and edge locations for content delivery, DDoS protection, and more.

### Customer's Responsibilities

Customers are responsible for the security "in" the cloud. This means that customers are responsible for securing their own data, applications, and configurations within the AWS environment. These responsibilities include:

* **Data Protection**: Customers must protect their data, including encryption and access controls for data stored in AWS services.

* **Identity and Access Management**: Customers are responsible for managing user access, permissions, and authentication within their AWS accounts.

* **Server and Application Security**: Customers must secure their virtual machines, containers, and applications, including patching, firewall configurations, and application-level securit

* **Network Security**: Customers are responsible for configuring network security groups, firewalls, and security settings for their VPCs (Virtual Private Clouds).

* **Compliance and Governance**: Customers are responsible for ensuring their applications and data meet regulatory requirements and industry-specific compliance standards.

