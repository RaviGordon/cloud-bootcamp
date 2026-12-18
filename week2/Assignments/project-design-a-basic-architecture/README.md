# Project - Design a Basic Architecture 

### Objective 

Develop a conceptual design for a cloud infrastructure supporting a web application.

### Task 1: Identify Components

### Load Balancer (ALB)

#### What problem does it solve?

Imagine a scenario of 10,000 users trying to use a application at the same time, you have 2 frontend servers, Instead of all the users connecting to one server a load balancer distributes incoming requests across available servers 

For example: 

. Request 1 -> Frontend server 1 

. Request 2 -> Frontend server 2 

and so on ...

The Load Balncer performs health checks and can stop sending traffic to unhealthy targets 

#### why I chose it:

. Load balancers distribute incoming trafic 

. improve avalibility , load balancers distribute traffic to multiple servers to prevent , trafic being distributed to one server and the server becomes overwhelmed , by distributing the traffic you are spreading the load across multiple servers to reduce bottleneck

. supports horizontal scailing , you can spin servers up or down dpending on the traffic being directed to the server

### Front End servers on EC2 

The front end is what someone interacts with for example :

. login pages 

. Dashboards 

. Menus 

. Forms 

. User Interactions 

### Horizontal Scaling 

Instead of upgrading one EC2 instance with more CPU , RAM and Storrage (Vertical scailing) we  add more instances or reduce instances depending on demand 

### Backend Servers

The backend handles the application logic.

For example:

. User authentication

. Processing requests

. Validating information

.  Communicating with databases

.  Processing transactions

The frontend communicates with the backend through APIs.

### Amazon RDS

The database stores application data.

For example:
. User accounts

. Customer information

. Orders

We could use Amazon RDS with PostgreSQL or MySQL

### Amazon S3

S3 could store:

.User-uploaded images 

. Documents

. Application files

. Backups

. Static assets
S3 automatically scales to accommodate stored objects, so we don't need to provision storage servers ourselves.

### Internet Gateway 

Internet connectivity for the VPC ,The public subnet's route table needs 0.0.0.0/0 to the Internet Gateway

## Task 2 Diagram the Architecture 

![Architecture diagram](Images/architecture-diagram.png)

## Key Features

### Multi AZ Depployment 

. App is deployed across two avalibility zones , If one Availability Zone becomes unavailable, resources in the other AZ can continue serving the application, depending on health of that AZ 

This approach improves application availability and reduces the impact of an Availability Zone failure, although it introduces additional infrastructure costs.

 horizontal scaling :

. Availability Zone A: Frontend EC2 and Backend EC2

. Availability Zone B: Frontend EC2 and Backend EC2

. ALB distributing incoming traffic across both zones

If an EC2 instance fails in AZ A, the ALB can route requests to healthy instances in AZ B.

### Auto Scaling Group 

. Replace unhealthy EC2 instances

. Add instances when demand increases

. Remove instances when demand decreases

. Distribute instances across configured AZs

### 2 RDS Databases across 2 AZs 

This was implemented to address failover , if one db fails , services can move onto the other db 

### Separate S3 Bucket 

Separate S3 Bucket for storrage reduces the load on the EC2 servers 

## security Considerations 

. VPC provides network isolation

. Public subnets host the internet-facing ALB

. Private subnets host EC2 application servers and RDS

. Security Groups control inbound and outbound traffic

. HTTPS encrypts communication between users and the application

 . IAM roles provide AWS permissions to EC2 instances

 ## Cost Consierations

 . Auto Scaling removes unnecessary EC2 capacity when demand decreases

.  EC2 instance sizes should match application requirements

.  RDS should be appropriately sized for expected database workloads

. Multi-AZ introduces additional costs but improves availability

