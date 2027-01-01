# Exercise - Design an AWS VPC

## Objective

The main goal of this task is to design a secure and highly available VPC architecture on AWS.

You will be required to utilise your understanding of Amazon Global Infrastructure, VPCs, subnets, route tables, Network Access Control Lists (NACLs), and NAT Gateways to design a cloud environment that is both scalable and secure.

## Scenario

Cloud Growth Limited, your company, intends to launch a new web application on AWS.

The application comprises a public-facing web component and a backend database. While the web component should be accessible from the internet, the database should only be accessible within the VPC.

Your objective is to create a VPC that meets these requirements while ensuring high availability and security.

## Architecture Diagram

![AWS VPC Architecture Diagram](Images/Exercise%20-%20Design%20an%20AWS%20VPC.jpg)

## Design Choices

### Availability Zones

I chose to host the application in the EU-WEST-1 region, which is the closest region to me, London.

I chose to use two Availability Zones (AZs). This increases availability because problems in one AZ should not affect the other. This enables my application to be more resilient, as a single AZ is not a point of failure, helping ensure the application can run at scale.

### Public and Private Subnets

Subnets are divisions of the VPC IP address range. This allows me to divide my IP addresses into different sections depending on the access and security requirements of each resource.

The NAT Gateway and web servers were placed in the public subnets because they need access to the internet. This connection is provided through the Internet Gateway (IGW).

A public route table and routes were added so that the public subnets have a route to the Internet Gateway.

The database and backend EC2 servers were placed in private subnets because I did not want them to have direct access to the internet.

They communicate with the web servers in the public subnets through the VPC network. They can access the internet for outbound traffic through the NAT Gateway.

Putting the database and backend servers in private subnets helps protect company data and business logic by preventing direct inbound internet access.

## VPC

A VPC is an isolated private network within your AWS cloud environment. It provides a separate space to host AWS cloud network resources.

### CIDR Blocks

I chose a `10.10.0.0/16` IP range for the VPC in the EU-WEST-1 region.

The `/16` CIDR notation provides 65,536 IPv4 addresses, giving the network room to accommodate additional resources as the application scales.

This would be beneficial if I needed to scale up resources due to a spike in internet traffic.

### Subnets

I chose the following subnet ranges to separate resources based on their access and security requirements:

- **Public subnet in AZ eu-west-1a:** `10.10.11.0/24`
- **Public subnet in AZ eu-west-1b:** `10.10.21.0/24`
- **Private database subnet:** `10.10.12.0/24`
- **Private backend EC2 subnet:** `10.10.13.0/24`

This allows me to separate IP addresses for resources that need public internet access from those that should remain private.

Separating the database and backend servers also creates additional network boundaries between different application components.