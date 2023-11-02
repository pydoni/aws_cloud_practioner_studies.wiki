# Containers

### Elastic Containers Service(ECS)

### What is Amazon ECS
Amazon ECS is a service that allows you to run, stop, and manage Docker containers on a cluster of Amazon Elastic Compute Cloud (Amazon EC2) instances or AWS Fargate, a serverless compute engine for containers. It abstracts the underlying infrastructure, making it easier to deploy and manage containerized applications.

### Key Features

* **Container Orchestration**: Amazon ECS manages the placement and scaling of containers across a cluster of EC2 instances or Fargate tasks.

* **Task Definitions**: You define your application's containers, resources, and dependencies in a task definition, making it easy to launch and manage containers with specific configurations.

* **Auto Scaling**: ECS can automatically scale your applications up or down based on defined CPU or memory thresholds.

* **Service Discovery**: Integration with Amazon Route 53 enables automatic DNS service discovery for containers.

* **Load Balancing**: Integrates with Elastic Load Balancing for distributing incoming traffic across your containers.

* **Security**: You can control access and permissions with AWS Identity and Access Management (IAM) and integrate with Virtual Private Cloud (VPC) for network isolation.

* **Task Scheduling**: ECS uses task scheduling to distribute containers across available instances based on resource requirements.

* **Managed Service**: ECS handles the underlying infrastructure, ensuring high availability, security, and scaling without manual intervention.

###  Applications

* Microservices architecture
* Web applications
* Batch processing
* Machine learning and data analytics
* IoT data processing
* Content delivery
* Continuous integration/continuous deployment (CI/CD) pipelines

### Related Services

* **AWS Fargate**: AWS Fargate is a serverless compute engine for containers that works seamlessly with Amazon ECS, allowing you to run containers without managing the underlying EC2 instances.

* **Elastic Load Balancing**: Used for distributing incoming traffic across ECS containers.

* **Amazon ECR**: A Docker container image registry service that integrates well with ECS for storing and managing container images.

* **Amazon VPC**: You can use Amazon Virtual Private Cloud for network isolation and enhanced security in ECS deployments.

* **AWS CloudFormation**: Infrastructure as Code service that can be used to create and manage ECS resources.

### Pricing
Amazon ECS pricing is based on the resources you consume, such as the number of EC2 instances, Fargate tasks, or data transfer costs. It includes separate charges for the underlying compute resources (EC2 instances or Fargate), data transfer, and other optional features like task placement policies.

***

### Elastic Kubernetes Service(EKS)

### What is Amazon Elastic Kubernetes Service (Amazon EKS)?
Amazon EKS is a fully managed service that allows you to easily deploy, manage, and scale containerized applications using Kubernetes. It abstracts the underlying infrastructure and takes care of tasks like cluster provisioning, patching, scaling, and load balancing, so you can focus on your application and not worry about the Kubernetes control plane.

### Key Features

* **Managed Kubernetes**: Amazon EKS handles the operational aspects of running Kubernetes clusters, including maintaining the control plane and worker nodes.
* **High Availability**: EKS offers high availability by spreading control plane components across multiple Availability Zones.
* **Auto Scaling**: You can easily scale your Kubernetes cluster to accommodate changes in workload.
* **Integration with AWS Services**: EKS integrates with various AWS services like Amazon RDS, AWS Identity and Access Management (IAM), and more.
* **Security**: EKS provides security features like VPC isolation, encryption, and IAM roles for pods.
* **Monitoring and Logging**: You can use Amazon CloudWatch and AWS CloudTrail for monitoring and auditing your EKS clusters.
* **Spot Instances**: You can leverage AWS Spot Instances for cost savings in your worker node groups.
* **Serverless Kubernetes with AWS Fargate**: EKS integrates with AWS Fargate to run containers without managing the underlying nodes.

### Applications

* Deploying and managing containerized applications in a production environment.

* Building microservices-based architectures.

* Running machine learning workloads using Kubernetes.

* Any scenario where you need to orchestrate containers and want to leverage the scalability and reliability of AWS infrastructure.

### Related Services

* **Amazon ECR**: Store and manage container images.

* **AWS (IAM)**: Manage permissions and access control for EKS clusters.

* **Amazon VPC** : EKS clusters are typically deployed within VPCs for network isolation.

* **AWS CloudWatch**: Monitor and gain insights into your EKS clusters.

* **AWS CloudTrail**: Provides audit and logging capabilities.

* **Amazon RDS, DynamoDB, and other AWS services**: Easily integrate with your EKS-based applications.

### Pricing
The pricing for Amazon EKS involves two main components:

* **Control Plane Cost**: This is the cost associated with the management and operation of the EKS control plane. It's typically a fixed hourly charge based on the number of hours the EKS cluster is active.

* **Compute Node Cost**: This is the cost of the EC2 instances or Fargate tasks you use for your worker nodes. You are billed for the compute resources you provision.

***
## Amazon Elastic Container Registry (ECR)

### What the Service Is
Amazon ECR is a fully managed Docker container registry service that makes it easy for developers to store, manage, and deploy Docker container images. It is tightly integrated with other AWS services, especially Amazon Elastic Container Service (ECS) and Amazon Kubernetes Service (EKS), to simplify the containerization and deployment of applications.

### Key Features
* **Private Registry**: Amazon ECR allows you to create and manage private Docker container registries, ensuring that your container images are secure and only accessible to authorized users and services.

* **Integration with AWS Services**: ECR is tightly integrated with other AWS services, such as Amazon ECS, Amazon EKS, AWS Lambda, and AWS Fargate, making it easier to deploy containers and serverless functions.

* **Scalability**: ECR can scale to accommodate large numbers of Docker images, ensuring that you can store and retrieve container images as needed.

* **Docker Image Lifecycle Management**: It provides features to manage the lifecycle of your container images, allowing you to automate the cleanup of old or unused images.

* **Cross-Region Replication**: ECR supports cross-region replication, allowing you to replicate your container images to different AWS regions for disaster recovery or low-latency access.

### Applications

* Containerization of applications and microservices.
* Continuous integration and continuous delivery (CI/CD) pipelines.
* Storing and managing Docker container images securely.
* Application deployment on AWS services like ECS and EKS.

### Related Services

* **Amazon ECS (Elastic Container Service)**: Used to run Docker containers on AWS.
* **Amazon EKS (Elastic Kubernetes Service)**: For deploying, managing, and scaling containerized applications using Kubernetes.
* **AWS Lambda**: Serverless compute service that can be used with container images stored in ECR.
* **AWS CodePipeline and AWS CodeBuild**: Used for building and deploying container images from source code.

### Pricing

Amazon ECR pricing is based on data storage (the amount of data stored in the registry) and data transfer (the data transferred out of the registry). 


***

## Differences between ECS and EKS

Amazon Elastic Kubernetes Service (Amazon EKS) and Amazon Elastic Container Service (Amazon ECS) are both container orchestration services provided by AWS, but they have some key differences:

###  **Orchestration Platform**

Amazon EKS uses Kubernetes as the container orchestration platform, which is an open-source, highly extensible, and widely adopted platform for container management.
Amazon ECS, on the other hand, is a proprietary AWS service that uses its own orchestration technology. While it may be simpler to set up and use for some workloads, it is not as widely adopted as Kubernetes.

### **Flexibility**

Amazon EKS provides more flexibility and control over your Kubernetes clusters. You have the ability to customize the Kubernetes environment and take advantage of a large ecosystem of Kubernetes tools and extensions.
Amazon ECS offers simplicity and ease of use, making it a great choice for users who want a more opinionated and managed container service with less configuration overhead.

### **Community and Ecosystem**

Kubernetes has a vast and active community with a wealth of resources, third-party tools, and community-driven support. This can be advantageous for solving a wide range of problems. Amazon ECS has a smaller community, and you may have limited options for third-party integrations compared to Kubernetes.

###  **Service Integration**

Amazon ECS integrates seamlessly with other AWS services like AWS Fargate, AWS Identity and Access Management (IAM), and AWS App Mesh, making it easier to build serverless and microservices-based applications. Amazon EKS also integrates with various AWS services, but it might require more configuration and management for some of these integrations.

### **Complexity**

Amazon EKS can be more complex to set up and manage due to the inherent complexity of Kubernetes. However, it provides more control and customization options.
Amazon ECS is designed to be simpler and more straightforward to use, making it a good choice for those who want to quickly deploy and manage containers without delving deeply into Kubernetes complexities.
### **Managed Control Plane**

Both EKS and ECS offer managed control planes, meaning AWS takes care of managing the control plane components (like the API server and etcd for EKS or the ECS control plane for ECS). This simplifies cluster management.
### **Pricing**

The pricing models for EKS and ECS are different. EKS has a control plane cost and compute node cost. ECS mainly charges for the compute resources (Fargate tasks or EC2 instances) used.

### **Which one should I use?**
In summary, your choice between Amazon EKS and Amazon ECS depends on your specific requirements and familiarity with the container orchestration systems. If you need fine-grained control, a large ecosystem, and are already using Kubernetes, EKS might be the better choice. If you prefer a simpler and more opinionated platform and want seamless integration with AWS services, ECS could be the right fit for your needs.