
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
<img width="1536" height="1024" alt="Amazon VPC Architecture Infographic" src="https://github.com/user-attachments/assets/24b584fc-5c69-47ee-8585-54cc2b4d14b3" />


## 4. Practical Implementation

### Step 1 – Opening the Amazon VPC Service in AWS Console

<img width="1901" height="909" alt="day5-1" src="https://github.com/user-attachments/assets/9072b354-659f-493c-bcca-dbf328ba3227" />


### Step 2 – Amazon VPC Dashboard

<img width="1888" height="907" alt="day5-2" src="https://github.com/user-attachments/assets/6e44a693-8112-4839-b6c2-764d3bdb6359" />


### Step 3 – Configuring VPC Creation Settings and IPv4 CIDR Block

<img width="1905" height="911" alt="day5-3" src="https://github.com/user-attachments/assets/57893d81-7992-4ba5-94b7-5672490fdc23" />
<img width="1907" height="908" alt="day5-4" src="https://github.com/user-attachments/assets/c3b65b76-5cc4-431c-99f6-c9f58d0cc6a0" />


### Step 4 – Successful Creation of the VPC

<img width="1900" height="912" alt="day5-5" src="https://github.com/user-attachments/assets/302c0e94-e83b-488d-a72a-c50e024bc8f0" />

### Step 5 – Opening the Internet Gateways Section

<img width="1900" height="912" alt="day5-5" src="https://github.com/user-attachments/assets/504820dd-7387-4ac3-989c-504be1a9d2f2" />


### Step 6 – Creating an Internet Gateway

<img width="1920" height="912" alt="day5-6" src="https://github.com/user-attachments/assets/95d7e746-2d11-4536-8d39-d2da8c682277" />


### Step 7 – Creating the Internet Gateway to the VPC

<img width="1920" height="909" alt="day5-7" src="https://github.com/user-attachments/assets/0c0d7f18-b5cd-4c38-8478-f61642cddf17" />


### Step 8 – Attaching the Internet Gateway to the VPC

<img width="1920" height="912" alt="day5-8" src="https://github.com/user-attachments/assets/fb309118-0749-4f26-8361-89f25b295d75" />
<img width="1920" height="906" alt="day5-9" src="https://github.com/user-attachments/assets/34ae012c-d0b3-47e0-8ff7-f153de735422" />


### Step 9 – Verifying the Internet Gateway Attachment

<img width="1908" height="909" alt="day5-10" src="https://github.com/user-attachments/assets/f3ebd295-b60b-4566-a914-d08f3cda0b65" />


### Step 10 – Opening and Creating the Subnets Section
<img width="1920" height="908" alt="day5-11" src="https://github.com/user-attachments/assets/734bf94a-7c94-44c1-b05c-c21dfd71fd5a" />



### Step 11 – Attaching VPC

<img width="1905" height="912" alt="day5-12" src="https://github.com/user-attachments/assets/2fc4fae6-60ed-47ee-8f3b-56cbaca2936c" />


### Step 12 – Configuring Public Subnet 1

<img width="1903" height="912" alt="day5-13" src="https://github.com/user-attachments/assets/cc362a7d-8fa1-4266-910b-48b8b83aa0f0" />


### Step 13 – Configuring Public Subnet 2

<img width="1895" height="908" alt="day5-14" src="https://github.com/user-attachments/assets/b0ba12ad-3fa3-4d6e-b5cf-ee041c816b57" />


### Step 14 – Configuring Private Subnet 1

<img width="1889" height="910" alt="day5-15" src="https://github.com/user-attachments/assets/125be841-40b9-495d-82a8-28d92a989a23" />

### Step 15 – Configuring Private Subnet 2

<img width="1905" height="908" alt="day5-16" src="https://github.com/user-attachments/assets/490f8a58-21d7-4f59-9fcc-75fb8e2386ae" />


### Step 16 – Successful Creation of Subnets

<img width="1920" height="909" alt="day5-17" src="https://github.com/user-attachments/assets/5b8b4e8d-bee5-4e10-928f-c93aec88f434" />


### Step 17 – Opening and Creating the Route Tables Section

<img width="1920" height="909" alt="day5-18" src="https://github.com/user-attachments/assets/23197e6f-c96d-4f7c-9ebd-813632f326a7" />


### Step 18 – Creating the Public Route Table

<img width="1920" height="903" alt="day5-20" src="https://github.com/user-attachments/assets/38e5eba4-610a-4f21-a6c2-d43835fcb7a0" />


### Step 19 – Creating the Private Route Table

<img width="1920" height="909" alt="day5-19" src="https://github.com/user-attachments/assets/32462479-3cbe-416f-a585-21d771b0e23e" />


### Step 20 – Associating Public Subnets with the Public Route Table
<img width="1920" height="906" alt="day5-21" src="https://github.com/user-attachments/assets/8bbd1da1-eecd-4b72-978c-606d96a64729" />

<img width="1920" height="910" alt="day5-22" src="https://github.com/user-attachments/assets/b08c1dc9-1dfa-499a-ad6a-cf4dd59a5152" />


### Step 21 – Edit Subnet associations

<img width="1899" height="909" alt="day5-23" src="https://github.com/user-attachments/assets/e407e52e-b50c-45e5-bb49-8b98b75e9e02" />


### Step 22 – Associating public and private subnets
<img width="1920" height="909" alt="day5-24" src="https://github.com/user-attachments/assets/2884cad1-93cc-4d92-999a-0118342e9fa0" />



### Step 23 – Opening the EC2 Instance Launch Page and Configuring EC2 Network Settings

<img width="1909" height="912" alt="day5-25" src="https://github.com/user-attachments/assets/1f65d7c5-ac67-4ca4-9379-be99ade44aa3" />
<img width="1911" height="909" alt="day5-26" src="https://github.com/user-attachments/assets/bea71dde-415f-4917-b3be-c79815af0c2e" />


### Step 24 – Launching the Instance

<img width="1902" height="907" alt="day5-27" src="https://github.com/user-attachments/assets/6fad5756-53fc-4279-921d-031df3deea15" />


### Step 25 - Connecting to the Ubuntu EC2 Instance Using SSH through Git Bash

<img width="1921" height="1020" alt="day5-28" src="https://github.com/user-attachments/assets/15aa86f7-09a1-4ca5-b00e-6097be219d0a" />


## 4. KEY LEARNINGS

- Understood the concept of Amazon VPC and how it provides an isolated virtual network in AWS.
- Learned how to configure IPv4 CIDR blocks and create public and private subnets.
- Understood the purpose of Internet Gateways and their role in providing internet connectivity.
- Learned how to create route tables and associate them with the appropriate subnets.
- Understood how to launch an EC2 instance in a public subnet and connect to it using SSH through Git Bash.

## 5. Conclusion

Successfully understood the process of configuring a Virtual Private Cloud (VPC) in AWS. Learned how to create and organize public and private subnets, configure an Internet Gateway, set up route tables, and establish connectivity through an EC2 instance.

This practical session provided hands-on experience with the basic networking components of AWS.
