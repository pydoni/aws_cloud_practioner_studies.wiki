# Compute Services

## EC2 (Amazon Elasctic Compute Cloud)

#### What is it?

EC2 is a web service that provides computacional capacity in the cloud. The goal of the service is to reduce hardware costs for an easy and fast. It offers reliability and security while attending to your needs.

The use of the service consists in the creation of virtual servers instances that are tailored for your needs. Each instance provides dozens of configurations that range from the definition of the operational system to the hardware specification. EC2 instances are highly customizable and allows the user to operate the instances as it was accessing any regular ssh server.

As it is a on-demand service, you can scale the computing capacity used as your applications need, scaling up to handle heavy computating tasks that occur occasionally or frequent, and as your applications usage decreases you can scale down your resources use.


#### Pricing

EC2 pricing are defined by two principal factors, hardware capacity and frequency of use.

On the subject of hardware capacity, EC2 instances hardware are divided in groups that works as tiers, each group provides a full computer with pre-selected hardware.

With your hardware specified the second factor is all about when and for how long your instance will be activated. Here we have 5 principal tiers:

**On-Demand Instances:** on-demand means that the price will be related to the elapsed amount of time that your instance has been up in seconds, in this tier there is not upfront payments and you are not locked to contracts, meaning that you can stop your instance anytime and pay for what you used. This is the most expensive plan.

**Saving Plans:** In this tier you make a commitment for a term of 1 or 3 years, where you commit to use the service for a defined amount of hours.

**Reserved Instances:** In this tier you make a commitment for a term of 1 or 3 years, where you commit to use an EC2 instance with an specific configuration in a determined amount of time.

**Spot Instances:** A spot instace appears occasionaly and can be acquired in auction like style, they are unused ec2 instances and their price can be 90% cheaper than on-demand instances. In this tier your application will only work when there is a spot instance available.

**On-Demand Capacity Reservations:** Reserve compute capacity for your EC2 instances in a specific Availability Zone for any duration of time.

## Elastic Beanstalk

#### What is it?

This service provides a fast way for the deployment and management of applications in the cloud. It saves you of all the hustle of learning and configure which infrastructure are needed to run your applications. With Elastic Beanstall you simply upload your application and it will automatically handle capacity provisioning, load balancing, scaling, and application health monitoring. it is compatible with applications developed in Go, Java, .NET, Node.js, PHP, Python, and Ruby.

#### Pricing

The cost of Elastic Beanstalk is related to the services that are used on the implementation of it, so if your application requires the use of EC2 instances or S3 buckets, the price will be defined by the services used by Beanstalk.

## Lambda

#### What is it?

Lambda is a service that allows serverless computing tasks. With it you just supply your code in a supported language and the service takes responsability on the management of compute resources, capacity provisioning automatic scaling, and logging. You can apply lambda on tasks like file processing, API backends and other applications that can be quickly scaled up and down as it is required.


#### Pricing

As a serverless service, it's price is related to the number of lambda requests and the time that each request takes to conclude, you also define the amount of memory that your lambda function will use, with other hardware specifications like CPU being proportionally to the ammount of memory selected.

## Lightsail

#### What is it?

Amazon Lightsail acts as a Virtual Private Server (VPS) provider that offers an easy way to implement and host applications in the cloud without requiring extensive knowledge of cloud technology. It provides everything you need to quickly deploy your project to the cloud at a low and predictable monthly price. It is recommended for small companies, students, and developers who are not familiar with cloud computing.


#### Pricing

The pricing of Lightsail follows a monthly based payment where you select the specifications that fullfils your needs, it has several categories of machines to rent for various purposes like virtual servers, containers, object storage and others. Their prices are low and predictable.

