
# INTERNSHIP DAILY REPORT

# Day 2 - AWS EC2 & Linux System Fundamentals

**(STU-00045)**

## 1. Aim

To understand the fundamentals of Amazon EC2 (Elastic Compute Cloud), learn how to launch and access a virtual server, and understand basic Linux system commands used for server administration.

## 2. Objectives

- Understand Amazon EC2 and cloud-based virtual machines.
- Learn how to select an Amazon Machine Image (AMI).
- Understand EC2 instance types.
- Create and configure an SSH key pair.
- Configure network settings and security groups.
- Understand EC2 storage configuration.
- Learn about On-Demand and Spot Instances.
- Launch and monitor an EC2 instance.
- Understand the process of connecting to a Linux server using SSH.

## 3. Introduction to Amazon EC2

Amazon Elastic Compute Cloud (EC2) is a service provided by Amazon Web Services (AWS) that allows users to create and manage virtual servers in the cloud.

These virtual servers are called EC2 instances. They provide computing resources such as CPU, memory, storage, and networking.

EC2 is widely used in DevOps for hosting applications, testing software, deploying websites, and managing cloud infrastructure.

## 4. Important EC2 Components

### 4.1 Amazon Machine Image (AMI)

An AMI is a template used to create an EC2 instance. It contains the operating system and other required software configurations.

### 4.2 Instance Type

An instance type determines the computing capacity of an EC2 virtual machine, including CPU, memory, and networking resources.

The instance type selected in this practical was **t3.micro**.

### 4.3 Key Pair

A key pair is used to securely connect to an EC2 instance. It consists of a public key and a private key.

In this practical, a key pair named **key1** was selected for SSH authentication.

### 4.4 Security Group

A security group acts as a virtual firewall that controls incoming and outgoing network traffic.

SSH traffic was enabled to allow connection to the Linux instance.

### 4.5 Storage

Storage provides disk space for the EC2 instance to store its operating system, applications, and files.

In this practical, a **20 GiB General Purpose SSD (gp3)** volume was configured.

## 5. Types of EC2 Purchasing Options

AWS provides different purchasing options for EC2 instances.

### 1. On-Demand Instances

Users pay for computing capacity based on usage without making long-term commitments.

### 2. Spot Instances

Spot Instances use available unused EC2 capacity at discounted prices. They can be interrupted by AWS when the capacity is needed elsewhere.

### 3. Reserved Instances

These provide discounted pricing in exchange for a commitment to a specific usage term.

### 4. Capacity Reservations

These allow users to reserve computing capacity for their EC2 instances in a particular Availability Zone.

## 5. Practical Implementation: Launching an EC2 Instance

### Screenshot 1: Launch Instance

<img width="600"  alt="Screenshot-01" src="https://github.com/user-attachments/assets/aaec870c-a437-40a8-9e10-1e6bfbec561f" />


### Screenshot 2: Launch Instance and Name Configuration

<img width="600" alt="day2-2" src="https://github.com/user-attachments/assets/a0602f89-46d2-4c48-8408-f1437516bdb0" />


### Screenshot 3: Ubuntu AMI and Instance Type Selection

<img width="600" alt="day2-3" src="https://github.com/user-attachments/assets/0b1de5bb-7139-4706-905f-993bde4a700f" />



### Screenshot 4: Key Pair and Network Configuration

<img width="600" alt="day2-4" src="https://github.com/user-attachments/assets/844b2541-45c5-4129-a314-3c21f84a97e7" />



### Screenshot 5: EC2 Storage Configuration

<img width="600" alt="day2-5" src="https://github.com/user-attachments/assets/d2bde555-bcc0-4821-b42a-1cebdc118142" />



### Screenshot 6: Spot Instance Purchasing Option


<img width="600" alt="day2-6" src="https://github.com/user-attachments/assets/be1541c9-9f76-4de1-b052-e60b192fb91b" />


### Screenshot 7: Final Instance Configuration

<img width="600" alt="day2-7" src="https://github.com/user-attachments/assets/6c45b3bd-4c16-4bdf-9c6d-a8d602dc6902" />



### Screenshot 8: Successful EC2 Instance Launch

<img width="600" alt="day2-8" src="https://github.com/user-attachments/assets/83a85c11-485d-458b-a860-c4159baaa4ef" />



### Screenshot 9: EC2 Instances Dashboard

<img width="600" alt="day2-9" src="https://github.com/user-attachments/assets/16203ebd-c639-433e-b864-df60f8b2ac99" />



### Screenshot 10: EC2 Instance Details


<img width="600" alt="day2-10" src="https://github.com/user-attachments/assets/c4d6963b-26dc-4abe-bebe-af570fe8c181" />


### Screenshot 11: Spot Request Details

<img width="600" alt="day2-11" src="https://github.com/user-attachments/assets/c14a0f18-17e5-465f-ba74-f19076e3c89e" />



### Screenshot 12: Selecting the EC2 Instance to Connect

<img width="600" alt="day2-12" src="https://github.com/user-attachments/assets/a57a9fb2-1fa2-41c9-b479-9ac14c56755a" />



### Screenshot 13: EC2 Instance Connect Options

<img width="600" alt="day2-13" src="https://github.com/user-attachments/assets/4fb27cff-8dfe-49d4-a929-67178724977e" />



### Screenshot 14: SSH Client Connection Instructions

<img width="600" alt="day2-14" src="https://github.com/user-attachments/assets/95745c51-4a24-45cc-946e-5306475c809c" />



## 6. Result

Successfully launched an Ubuntu-based Amazon EC2 instance using the AWS Management Console. Configured the AMI, instance type, key pair, network settings, security group, and storage. Also learned the SSH connection procedure and verified the instance status and Spot request.

## 7. Conclusion

This practical provided hands-on experience with Amazon EC2 and its configuration process. It helped in understanding virtual machines, cloud infrastructure, Spot Instances, security groups, and SSH-based remote access to Linux servers. These concepts form an important foundation for further DevOps activities.
