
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

<img width="600" alt="Screenshot-02" src="https://github.com/user-attachments/assets/5da7d829-f009-4906-ae41-cca8a8205819" />


### Screenshot 3: Ubuntu AMI and Instance Type Selection

<img width="600" alt="Screenshot-03" src="https://github.com/user-attachments/assets/b58bbb95-dd89-4d12-99c9-378eb516e601" />


### Screenshot 4: Key Pair and Network Configuration

<img width="600" alt="Screenshot-04" src="https://github.com/user-attachments/assets/79c6ae73-ab66-482e-9d24-548839f9c151" />


### Screenshot 5: EC2 Storage Configuration

<img width="600" alt="Screenshot-05" src="https://github.com/user-attachments/assets/72326a09-4791-42a3-bc31-ed1934204d9c" />


### Screenshot 6: Spot Instance Purchasing Option

<img width="600" alt="Screenshot-06" src="https://github.com/user-attachments/assets/b8c80e12-f343-499c-8cff-d1682ae58222" />


### Screenshot 7: Final Instance Configuration

<img width="600" alt="Screenshot-07" src="https://github.com/user-attachments/assets/f743ee65-e5fd-4a7a-88a5-4313cab18c23" />


### Screenshot 8: Successful EC2 Instance Launch

<img width="600" alt="Screenshot-08" src="https://github.com/user-attachments/assets/c93328d4-afce-4831-a9e9-1350bbb73413" />


### Screenshot 9: EC2 Instances Dashboard

<img width="600" alt="Screenshot-09" src="https://github.com/user-attachments/assets/30701e42-242a-449d-ba5a-ea375ecdc5b3" />


### Screenshot 10: EC2 Instance Details

<img width="600" alt="Screenshot-10" src="https://github.com/user-attachments/assets/02508d74-864f-4bce-bd47-21e6057b3dcf" />


### Screenshot 11: Spot Request Details

<img width="600" alt="Screenshot-11" src="https://github.com/user-attachments/assets/b0993669-d185-41cf-93db-341107a5cbd9" />


### Screenshot 12: Selecting the EC2 Instance to Connect

<img width="600" alt="Screenshot-12" src="https://github.com/user-attachments/assets/717bdeb7-0d1f-4554-a7b3-ed109958f85c" />


### Screenshot 13: EC2 Instance Connect Options

<img width="600" alt="Screenshot-13" src="https://github.com/user-attachments/assets/2fa724f8-c329-4183-8218-760795f0d05d" />


### Screenshot 14: SSH Client Connection Instructions

<img width="600" alt="Screenshot-14" src="https://github.com/user-attachments/assets/c2cdf023-78ca-49ab-b6ad-683bb6ff0c4a" />


## 6. Result

Successfully launched an Ubuntu-based Amazon EC2 instance using the AWS Management Console. Configured the AMI, instance type, key pair, network settings, security group, and storage. Also learned the SSH connection procedure and verified the instance status and Spot request.

## 7. Conclusion

This practical provided hands-on experience with Amazon EC2 and its configuration process. It helped in understanding virtual machines, cloud infrastructure, Spot Instances, security groups, and SSH-based remote access to Linux servers. These concepts form an important foundation for further DevOps activities.
