
# INTERNSHIP DAILY REPORT

# Day 5 - AMAZON VPC AND NETWORK ESSENTIALS

**(STU-00045)**

## 1. Objective

To understand Amazon Virtual Private Cloud (VPC) and the fundamentals of computer networking. To learn about IP addresses, CIDR notation, IPv4, IPv6, subnets, route tables, and Internet Gateways used in AWS networking.

## 2. Concepts Learned

### 2.1 Introduction to Amazon VPC

Amazon VPC stands for Amazon Virtual Private Cloud. It is a networking service provided by AWS that allows users to create a logically isolated virtual network within the AWS Cloud.

A network is a connection of devices that communicate with each other. Each device is identified using an IP address.

Amazon VPC provides control over the network configuration, including IP address ranges, subnets, route tables, and Internet Gateways.

**Main components of Amazon VPC:**

1. Subnets
2. Route Tables
3. Internet Gateway (IGW)

### 2.2 Network Essentials

Networking is the process of connecting multiple devices so that they can communicate and share information. IP addresses are used to identify devices on a network.

### 2.3 CIDR (Classless Inter-Domain Routing)

CIDR stands for Classless Inter-Domain Routing. It is a method used to represent IP address ranges and divide networks into smaller subnetworks.

CIDR notation consists of an IP address followed by a slash and a prefix length.

**Example: 108.0.0.0/24**

- 108.0.0.0 represents the network address.
- /24 represents the number of bits used for the network portion.
- CIDR helps determine the IP address range and the number of addresses available in a network.

**Formula to calculate the total number of IPv4 addresses:**

2^(32-n)

Where:

- 32 represents the total number of IPv4 bits.
- n represents the CIDR prefix length.

For example, for 108.0.0.0/24:

2^(32-24) = 2^8 = 256

Therefore, the CIDR block contains 256 IP addresses.

### 2.4 Types of IP Addresses

There are two main versions of IP addresses:

**1. IPv4 (Internet Protocol Version 4):**

Uses a 32-bit address divided into four blocks. Each block contains 8 bits and is called an octet.

Example: 108.0.0.0

- Total bits: 32
- Number of octets: 4
- Each octet contains 8 bits.
- Each octet has a value ranging from 0 to 255.

**2. IPv6 (Internet Protocol Version 6):**

A newer version of the Internet Protocol designed to provide a much larger address space than IPv4.

### 2.5 Subnets

A subnet is a logical subdivision of a VPC network. It helps organize AWS resources and manage network communication.

There are two main types of subnets:

- **Public Subnet:** A subnet whose associated route table has a route to an Internet Gateway, allowing resources to communicate with the internet when their network configuration permits it.

- **Private Subnet:** A subnet that does not have a direct route to an Internet Gateway. It is generally used for internal resources.

### 2.6 Route Tables

A route table contains a set of rules called routes that determine where network traffic is directed.

- Every subnet is associated with a route table.
- Route tables control the flow of network traffic.
- A route to an Internet Gateway allows a subnet to provide internet connectivity.
- A newly created subnet in a custom VPC is private by default until the required internet route is configured.

### 2.7 Internet Gateway (IGW)

An Internet Gateway is an AWS component that allows communication between a VPC and the internet.

**Functions:**

- Connects a VPC to the internet.
- Supports communication between public subnet resources and the internet.
- Must be attached to the VPC.

## 4. Practical Implementation

### Step 1 – Opening the Amazon VPC Service in AWS Console

![Step 1](images/Screenshot-01.png)

### Step 2 – Amazon VPC Dashboard

![Step 2](images/Screenshot-02.png)

### Step 3 – Configuring VPC Creation Settings and IPv4 CIDR Block

![Step 3](images/Screenshot-03.png)

### Step 4 – Successful Creation of the VPC

![Step 4](images/Screenshot-04.png)

### Step 5 – Opening the Internet Gateways Section

![Step 5](images/Screenshot-05.png)

### Step 6 – Creating an Internet Gateway

![Step 6](images/Screenshot-06.png)

### Step 7 – Creating the Internet Gateway to the VPC

![Step 7](images/Screenshot-07.png)

### Step 8 – Attaching the Internet Gateway to the VPC

![Step 8](images/Screenshot-08.png)

### Step 9 – Verifying the Internet Gateway Attachment

![Step 9](images/Screenshot-09.png)

### Step 10 – Opening and Creating the Subnets Section

![Step 10](images/Screenshot-10.png)

### Step 11 – Attaching VPC

![Step 11](images/Screenshot-11.png)

### Step 12 – Configuring Public Subnet 1

![Step 12](images/Screenshot-12.png)

### Step 13 – Configuring Public Subnet 2

![Step 13](images/Screenshot-13.png)

### Step 14 – Configuring Private Subnet 1

![Step 14](images/Screenshot-14.png)

### Step 15 – Configuring Private Subnet 2

![Step 15](images/Screenshot-15.png)

### Step 16 – Successful Creation of Subnets

![Step 16](images/Screenshot-16.png)

### Step 17 – Opening and Creating the Route Tables Section

![Step 17](images/Screenshot-17.png)

### Step 18 – Creating the Public Route Table

![Step 18](images/Screenshot-18.png)

### Step 19 – Creating the Private Route Table

![Step 19](images/Screenshot-19.png)

### Step 20 – Associating Public Subnets with the Public Route Table

![Step 20](images/Screenshot-20.png)

### Step 21 – Edit Subnet associations

![Step 21](images/Screenshot-21.png)

### Step 22 – Associating public and private subnets

![Step 22](images/Screenshot-22.png)

### Step 23 – Opening the EC2 Instance Launch Page and Configuring EC2 Network Settings

![Step 23](images/Screenshot-23.png)

### Step 24 – Launching the Instance

![Step 24](images/Screenshot-24.png)

### Step 25 - Connecting to the Ubuntu EC2 Instance Using SSH through Git Bash

![Step 25](images/Screenshot-25.png)

## 4. KEY LEARNINGS

- Understood the concept of Amazon VPC and how it provides an isolated virtual network in AWS.
- Learned how to configure IPv4 CIDR blocks and create public and private subnets.
- Understood the purpose of Internet Gateways and their role in providing internet connectivity.
- Learned how to create route tables and associate them with the appropriate subnets.
- Understood how to launch an EC2 instance in a public subnet and connect to it using SSH through Git Bash.

## 5. Conclusion

Successfully understood the process of configuring a Virtual Private Cloud (VPC) in AWS. Learned how to create and organize public and private subnets, configure an Internet Gateway, set up route tables, and establish connectivity through an EC2 instance.

This practical session provided hands-on experience with the basic networking components of AWS.
