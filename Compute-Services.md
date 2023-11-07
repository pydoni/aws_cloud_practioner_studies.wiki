
## Amazon Elastic Compute Cloud (EC2)

### What the Service is

EC2 is a web service that provides computacional capacity in the cloud. The goal of the service is to reduce hardware costs for an easy and fast. It offers reliability and security while attending to your needs.

The use of the service consists in the creation of virtual servers instances that are tailored for your needs. Each instance provides dozens of configurations that range from the definition of the operational system to the hardware specification. EC2 instances are highly customizable and allows the user to operate the instances as it was accessing any regular ssh server.

As it is a on-demand service, you can scale the computing capacity used as your applications need, scaling up to handle heavy computating tasks that occur occasionally or frequent, and as your applications usage decreases you can scale down your resources use.

### Key Features

* **Scalability**: EC2 allows you to scale your compute capacity up or down based on your needs, ensuring you have the right resources when you need them.

* **Instance Types**: EC2 offers a wide variety of instance types optimized for different workloads, such as compute-optimized, memory-optimized, GPU-powered, and more.

* **Operating System Support**: You can run various operating systems, including Linux, Windows, and others.

* **Customization**: EC2 instances can be customized with additional resources like CPU, memory, and storage, as well as configured with different networking options.

* **Security**: AWS provides features for secure instances, including Virtual Private Cloud (VPC), security groups, and identity and access management (IAM).

* **Elastic Load Balancing**: You can use Elastic Load Balancing to distribute incoming traffic across multiple instances for high availability.

* **Auto Scaling**: EC2 can be used in combination with Auto Scaling to automatically adjust the number of instances to handle varying workloads.

* **Data Storage**: AWS offers various storage options like Amazon EBS (Elastic Block Store) and Amazon S3 (Simple Storage Service) for different storage needs.

### Applications

* Hosting websites and web applications

* Running databases and big data analytics

* Machine learning and artificial intelligence workloads

* Content delivery

* Development and testing environments

* High-performance computing (HPC)

* Batch processing

* Disaster recovery

### Related Services

* **Amazon RDS**: For managed relational databases.

* **Amazon S3**: For scalable object storage.

* **AWS Lambda**: For serverless computing.

* **Amazon VPC**: For network isolation and configuration.

* **Amazon EBS**: For scalable block storage volumes.

* **Amazon Auto Scaling**: For automated instance scaling.

* **Amazon Elastic Load Balancing**: For distributing traffic across instances.

* **AWS Identity and Access Management (IAM)**: For managing user access and permissions.


### Pricing

EC2 pricing is defined by two principal factors, hardware capacity and frequency of use.

On the subject of hardware capacity, EC2 instances hardware are divided in groups that works as tiers, each group provides a full computer with pre-selected hardware.

With your hardware specified the second factor is all about when and for how long your instance will be activated. Here we have 5 principal tiers:

**On-Demand Instances:** on-demand means that the price will be related to the elapsed amount of time that your instance has been up in seconds, in this tier there is not upfront payments and you are not locked to contracts, meaning that you can stop your instance anytime and pay for what you used. This is the most expensive plan.

**Saving Plans:** In this tier you make a commitment for a term of 1 or 3 years, where you commit to use the service for a defined amount of hours.

**Reserved Instances:** In this tier you make a commitment for a term of 1 or 3 years, where you commit to use an EC2 instance with an specific configuration in a determined amount of time.

**Spot Instances:** A spot instace appears occasionaly and can be acquired in auction like style, they are unused ec2 instances and their price can be 90% cheaper than on-demand instances. In this tier your application will only work when there is a spot instance available.

**On-Demand Capacity Reservations:** Reserve compute capacity for your EC2 instances in a specific Availability Zone for any duration of time.

## Elastic Beanstalk

### What is it?

Amazon Elastic Beanstalk is a Platform as a Service (PaaS) offering from Amazon Web Services (AWS) that simplifies the deployment and management of web applications. It abstracts away much of the underlying infrastructure management, allowing developers to focus on writing code and deploying applications 
saving you of all the hustle of learning and configure which infrastructure are needed to run your applications. With Elastic Beanstall you simply upload your application and it will automatically handle capacity provisioning, load balancing, scaling, and application health monitoring.

### Key Features

* **Ease of Deployment**: Elastic Beanstalk streamlines the application deployment process. You can simply upload your code, and it takes care of the rest, including resource provisioning, load balancing, auto-scaling, and application health monitoring.

* **Programming Language Support**: Elastic Beanstalk supports a variety of programming languages and frameworks, including Java, .NET, PHP, Node.js, Python, Ruby, Go, and more. This flexibility allows developers to work with their preferred languages and tools.

* **Auto-Scaling**: It automatically adjusts the number of instances in your environment to handle changes in incoming traffic. This ensures your application can handle increased load without manual intervention.

* **Load Balancing**: Elastic Beanstalk uses Elastic Load Balancing to distribute incoming traffic across multiple instances, improving fault tolerance and application availability.

* **Managed Environment**: AWS manages the underlying infrastructure, including the operating system, web server, and runtime environments, so you can focus on your code and application logic.

* **Monitoring and Diagnostics**: Elastic Beanstalk integrates with AWS CloudWatch to provide detailed monitoring and logging, allowing you to gain insights into your application's performance and troubleshoot issues.

* **Customization**: While Elastic Beanstalk abstracts much of the infrastructure, you can still customize your environment by modifying configuration settings and adding resources, allowing you to tailor the environment to your specific needs.

### Applications

* Web applications.

* RESTful APIs.

* Content management systems (CMS).

* E-commerce websites.

* Microservices and serverless applications

### Related Services

* **Amazon RDS**: Use Amazon Relational Database Service for managed relational databases like MySQL, PostgreSQL, or SQL Server.

* **Amazon S3**: Store and serve static content or assets like images and videos from Amazon Simple Storage Service.

* **Amazon CloudFront**: Use Amazon's content delivery network to distribute content globally.

* **AWS CodePipeline**: Automate your application's build and deployment process with AWS CodePipeline.

* **AWS CodeBuild**: Automate the build and testing of your application code.

* **AWS CodeCommit**: Host your source code repositories for version control.

### Pricing

The cost of Elastic Beanstalk is related to the services that are used on the implementation of it, so if your application requires the use of EC2 instances or S3 buckets, the price will be defined by the services used by Beanstalk.

## Lambda

### What the Service is

Lambda is a service that allows serverless computing tasks. With it you just supply your code in a supported language and the service takes responsability on the management of compute resources, capacity provisioning automatic scaling, and logging. You can apply lambda on tasks like file processing, API backends and other applications that can be quickly scaled up and down as it is required.

### Key Features

* **Serverless Computing**: Lambda eliminates the need to manage servers, ensuring you only pay for the compute time consumed.

* **Event-Driven**: Lambda can respond to a wide range of events, including changes in AWS services, custom events, HTTP requests, and more.

* **Scalability**: It automatically scales your functions based on incoming requests, ensuring high availability and performance.

* **Extensive Language Support**: Lambda supports multiple programming languages, including Node.js, Python, Java, C#, Ruby, and more.

* **Integrated with AWS Services**: Seamlessly integrate Lambda with other AWS services, such as S3, DynamoDB, API Gateway, and SNS, to build powerful applications.

* **Customizable Resource Allocation**: You can configure the amount of memory allocated to your functions, allowing for performance optimization and cost control.

* **Versioning and Alias**: Easily manage different versions of your functions and create aliases for seamless updates and rollbacks.

* **Logging and Monitoring**: AWS CloudWatch provides logging and monitoring capabilities to help you track and troubleshoot your Lambda functions.

* **VPC Integration**: Run Lambda functions within your Virtual Private Cloud (VPC) for network isolation and secure access to resources.

### Applications

* **Real-time Data Processing**: Lambda can process and analyze data streams in real-time, making it suitable for IoT applications, analytics, and more.

* **APIs and Microservices**: You can create serverless APIs using API Gateway and Lambda, making it easy to build and deploy microservices.

* **File Processing**: Lambda can automatically process files uploaded to Amazon S3 or trigger actions on file changes.

* **Automation**: Automate tasks and workflows by triggering Lambda functions in response to events or schedule-based triggers.

* **Chatbots**: You can build chatbots that respond to messages from messaging platforms using Lambda.

* **Image and Video Processing**: Perform image and video processing tasks, like thumbnail generation and format conversion, using Lambda functions.

* **Security and Compliance**: Implement security and compliance checks and remediation actions using Lambda for security automation.

### Related Services

* **Amazon API Gateway**: Used in conjunction with Lambda to create RESTful APIs and manage API traffic.

* **Amazon S3**: Commonly used with Lambda for processing and storing files and objects.

* **Amazon DynamoDB**: Used to build serverless, highly scalable applications with Lambda.

* **Amazon SNS**: Trigger Lambda functions based on topics or events from Simple Notification Service.

* **AWS Step Functions**: Orchestrate multiple Lambda functions and services to create complex workflows.

* **AWS CloudWatch**: Monitor and log Lambda functions for performance and troubleshooting.

### Pricing

As a serverless service, it's price is related to the number of lambda requests and the time that each request takes to conclude, you also define the amount of memory that your lambda function will use, with other hardware specifications like CPU being proportionally to the ammount of memory selected.

## Lightsail

### What the Service is

Amazon Lightsail acts as a Virtual Private Server (VPS) provider that offers an easy way to implement and host applications in the cloud without requiring extensive knowledge of cloud technology. It provides everything you need to quickly deploy your project to the cloud at a low and predictable monthly price. It is recommended for small companies, students, and developers who are not familiar with cloud computing.

### Key Features

* **Instance Types**: Lightsail instances come in various sizes to meet different performance and resource requirements.

* **Operating Systems**: You can choose from various operating systems, including Linux and Windows.

* **One-Click Apps**: Lightsail includes pre-configured, one-click installations for popular applications like WordPress, Joomla, LAMP, Node.js, and more.

* **Snapshots**: You can create backups (snapshots) of your instances, enabling data recovery and easy scaling.

* **Load Balancers**: Lightsail offers load balancing to distribute incoming traffic across multiple instances for high availability.

* **Managed Databases**: Lightsail also provides managed database services for popular database engines like MySQL and PostgreSQL.

* **Scalability**: You can easily resize your instances or add additional storage as needed.

* **Monitoring and Alerts**: Lightsail includes basic monitoring and alerting capabilities to keep track of your instance's performance.

* **Static IP Addresses**: You can attach static IP addresses to your instances, making it easier to maintain consistent access.

### Applications

* **Web Hosting**: Host websites, blogs, and web applications.

* **Development and Testing**: Use Lightsail instances for software development, testing, and staging environments.

* **Small to Medium Web Apps**: Run smaller-scale web applications, content management systems, and e-commerce sites.

* **Simple Workloads**: Ideal for workloads that do not require the complexity of AWS's more comprehensive services.

### Related Services

While Amazon Lightsail is designed to be a standalone service, it can also be integrated with other AWS services for additional capabilities. You can link Lightsail with services like Amazon RDS for managed databases, Amazon S3 for scalable storage, or AWS CloudFront for advanced content delivery.

### Pricing

The pricing of Lightsail follows a monthly based payment where you select the specifications that fullfils your needs, it has several categories of machines to rent for various purposes like virtual servers, containers, object storage and others. Their prices are low and predictable.

