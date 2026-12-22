# Week 3 – Project – Create Your Architecture

## Part 1: Traditional Server Scaling Design

### Design Overview

I have chosen to design the architecture for an Ecommerce platform. I chose a Microservices architecture, the reason for this; changes to one service do not affect other services, each service has its own code base and business logic.

Another reason is scalability, services can scale out independently to meet demand, without having to scale out the whole application. Microservices are flexible, developers can pick the best tools for each service. For example, one service could be in Python, another being in Go.

Another reason is resiliency, failure in one microservice does not bring down the whole application, this makes the system more reliable as there are fewer single points of failure.

Microservices support agile development, this allows for continuous deployment and integration, which allows for quicker deployments, updates and patches.

I chose to add a load balancer to my architecture, this distributes incoming traffic to different servers, which helps with reliability as one server does not become a bottleneck from experiencing heavy spikes in traffic. It also distributes traffic between the two availability zones.

To help with reliability I have chosen to have two availability zones which reduces the dependence on one physical location. Application services in both availability zones allow the application layer to continue to operate if one AZ becomes unavailable.

I decided to add caching to the products services; this is beneficial because if a user has been on the ecommerce store before, products are stored in cache rather than the database. This creates faster data retrieval, which enhances the efficiency and performance of the ecommerce site, reducing response time and latency.

Caching improves scalability as the number of requests to a database increases, creating a strain on the database, which can lead to slower response times. Caching solves this by serving data directly to the application, which reduces the amount of work the backend has to do.

The biggest benefit is cost as accessing data from cache requires less computing power than querying a database, which means lower compute resources and therefore lower overheads to a business.

### High Level Architecture Diagram

![High-level architecture diagram](Images/High-level-diagmram-server.jpg)

### Vertical and Horizontal Scaling

#### Vertical Scaling

Vertical scaling is the increase of compute power, e.g. adding more RAM or a faster CPU, or using a database in a cloud platform with more storage or faster storage such as an SSD. This is done to handle more workload.

**Benefits**

- More processing power.
- More memory to handle workloads.
- Can be simpler to implement rather than adding multiple servers.

**Limitations**

- There is a limit to how much you can upgrade a server.
- More powerful hardware can become expensive.
- Upgrading may require downtime, depending on the environment.
- The server remains a potential single point of failure.

#### Horizontal Scaling

This is the process of adding more servers to distribute the workload, instead of increasing resources of an existing server.

For my e-commerce application, if there was a significant increase in traffic, as an example Black Friday, additional servers could be added to handle the increase in demand. The load balancer would distribute incoming traffic between the available servers.

**Benefits**

- Distributes workloads across multiple servers.
- Can improve availability and fault tolerance.
- Servers can be introduced as demand increases.
- Capacity can be increased without upgrading one individual server.

**Limitations**

- More infrastructure to manage.
- Requires traffic distribution through a load balancer.
- Additional servers introduce additional cost.
- Applications need to handle shared state and data consistently.

## Part 2: Serverless Architecture Design

![Serverless architecture diagram](Images/serverless.jpg)

### Key Design Choices

- Lambda for backend processing.
- DynamoDB for database storage.
- API Gateway for endpoint management.
- S3 and CloudFront for frontend hosting and delivery.
- EventBridge for event-driven processes.
- Cognito for authentication and authorisation integration.

### Scaling and Management

One of the main benefits of vertical scaling is the simplicity of just increasing CPU and memory resources. However, one of the limitations is that it is limited by the maximum capacity of the server. Every time the server runs out of capacity you would have to go and change the instance type. You will eventually reach a point where you cannot upgrade the server any further.

Horizontal scaling is the process of increasing the number of servers (EC2) to handle an increase in traffic. You can utilise horizontal groups to horizontally scale and add more instances as workload increases. This improves an application's availability and fault tolerance.

Serverless scaling, AWS Lambda represents a serverless architecture, this automatically manages the scaling of the application.

Each new request triggers a new instance of the Lambda function, AWS handles the scaling, this allows the application to adapt to any amount of traffic automatically. Each Lambda function operates independently, without any intervention.

This is a big benefit to development teams as they just need to focus on the application code and AWS manages the scaling and provisioning automatically.

### Cost Efficiency

| Factor | Traditional | Serverless |
|---|---|---|
| Normal Traffic | Pay for running EC2 capacity, even when utilisation is low. | Generally, pay for requests and execution, on top of other service charges. |
| Increased Traffic | May need additional EC2 instances. | Lambda scales with demand. |
| Low Traffic | Can leave unused server capacity. | Often more cost efficient for intermittent workloads. |
| High Sustained Traffic | Reserved or committed compute can be cost effective. | High request volumes and execution time can increase costs. |

Serverless isn't automatically cheaper. For example, if my e-commerce platform receives 1 million requests consistently throughout a day, running dedicated EC2 infrastructure could potentially be cheaper than paying for triggering every Lambda function.

### Cost Predictability

**Traditional** – Costs are easier to estimate because you know how many EC2s you have running and how much each server costs. Auto Scaling can still cause costs to go up and down.

**Serverless** – Cost depends on traffic, including requests, execution duration and data transfer. An unexpected increase in traffic can increase the bill.

Traditional infrastructure can offer more predictable baseline costs, whereas serverless can offer more flexibility when demand varies.

### Response to Traffic Spikes

| Traditional | Serverless |
|---|---|
| Load balancer distributes incoming traffic. | API Gateway receives incoming requests. |
| Auto Scaling launches additional EC2 instances. | Lambda scales execution environments automatically. |
| New instances need time to launch and pass health checks. | Lambda can scale quickly, but concurrency limits and cold starts can affect performance. |
| You need to maintain sufficient capacity to handle demand while scaling. | You don't need to manage individual application servers. |

### Development Workflows

Serverless requires less day-to-day infrastructure maintenance because AWS manages the underlying infrastructure. This makes it a popular choice for developers as it allows them to focus more on writing and maintaining code, instead of managing individual servers.

Traditional architecture, engineers are responsible for managing EC2 instances, operating system updates, security patches and server capacity.

In a serverless environment developers are still responsible for application code, security permissions, configuration and monitoring.

### Deployment Workflow

Serverless architecture can make deployment simpler because individual Lambda functions can be updated independently without having to redeploy the entire application.

For example, if I made a change to the checkout functionality of my e-commerce platform, I could deploy the updated checkout Lambda function without affecting other services.

With traditional architecture, application updates need to be deployed to the EC2 instances. This can involve deploying across multiple servers and ensuring they are all running the correct version.

This makes serverless a good option for applications using microservices, as individual functions can be developed and deployed independently.

### Suitability for Different Applications

#### Business A – Established Online Retailer

- Receives millions of requests consistently.
- Has predictable daily traffic.
- Has an established infrastructure team.
- Runs several resource-intensive applications.

#### Business B – New Online Retailer

- Receives relatively little traffic initially.
- Experiences unpredictable spikes during promotions.
- Has a small development team.
- Wants to minimise infrastructure management.

#### Business A – Traditional Architecture

I would recommend traditional architecture for Business A because it receives consistent traffic and has predictable infrastructure requirements. This makes it easier to plan capacity and manage costs. The business also has an infrastructure team capable of maintaining the servers and would benefit from the compute resources available through traditional infrastructure for its resource-intensive applications.

#### Business B – Serverless Architecture

I would recommend serverless architecture for Business B because Lambda can automatically scale to handle increases in traffic, making it suitable for unpredictable workloads and sudden traffic spikes.

AWS also manages the underlying infrastructure, reducing the amount of infrastructure management required. This allows the development team to focus more on writing application code and maintaining the codebase rather than managing servers.