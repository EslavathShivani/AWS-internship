
# INTERNSHIP DAILY REPORT

# Day 14 – AWS NAT Gateway

**(STU-00045)**

## 1. Objectives

- To understand the concept and purpose of a NAT Gateway in AWS.
- To learn the difference between public and private subnets.
- To understand the role of Internet Gateway and NAT Gateway.
- To learn how to create and configure a VPC.
- To understand the use of Elastic IP addresses.
- To configure public and private route tables for internet connectivity.
- To enable private subnet resources to access the internet securely.

## 2. Concepts Learned

**1. VPC (Virtual Private Cloud):** Learned how to create an isolated virtual network in AWS to manage cloud resources.

**2. Public Subnet:** Understood how public subnets provide internet connectivity through an Internet Gateway.

**3. Private Subnet:** Learned how private subnets keep resources inaccessible through direct internet connections.

**4. Internet Gateway (IGW):** Understood how an Internet Gateway enables communication between a VPC and the public internet.

**5. NAT Gateway:** Learned how private subnet resources can access the internet without allowing direct incoming internet connections.

**6. Elastic IP:** Understood how a static public IPv4 address is associated with a NAT Gateway.

**7. Route Tables:** Learned how public and private route tables direct network traffic through the appropriate gateways.

**8. IGW vs NAT Gateway:** Understood the differences between Internet Gateway and NAT Gateway based on their functionality and usage.

## 3. Practical Implementation

### Step 1 – Creating a VPC

Opened the AWS VPC console and created a new Virtual Private Cloud (VPC). This VPC acts as the main network environment for the public and private resources.

<img width="940" height="448" alt="image" src="https://github.com/user-attachments/assets/662f2cea-3c96-46a7-bf3d-33e3f9d79ba6" />


### Step 2 - Creating an Internet Gateway

Created an Internet Gateway from the VPC console. It is required to establish internet connectivity for resources in the public subnet.

<img width="940" height="448" alt="image" src="https://github.com/user-attachments/assets/5a36661e-e31c-4336-bd5b-33a247c1fb95" />


### Step 3 - Attaching Internet Gateway to VPC

Attached the newly created Internet Gateway to the VPC so that the VPC could communicate with the internet through it.

<img width="940" height="445" alt="image" src="https://github.com/user-attachments/assets/5e15b553-7173-43f6-b261-3dc70c2c4c20" />


### Step 4 - Creating a Public Subnet

Created a public subnet inside the VPC. This subnet is intended to host resources that require direct internet connectivity.


<img width="940" height="446" alt="image" src="https://github.com/user-attachments/assets/8c7c01b0-f177-4bf5-8604-b3c503b06872" />

### Step 5: Creating a Private Subnet

Created another subnet inside the same VPC to host resources that should not have direct internet access.


<img width="940" height="453" alt="image" src="https://github.com/user-attachments/assets/f4b50e0d-0ff4-44cb-a29a-03c85272244c" />

### Step 6 - Creating a Public Route Table

Created a separate route table for the public subnet to control its network traffic.

<img width="940" height="446" alt="image" src="https://github.com/user-attachments/assets/d496416b-c2d5-42d5-8ad2-83723012b8af" />


### Step 7 - Configuring the Public Route Table

Added a route with the Internet Gateway as the target to allow internet-bound traffic from the public subnet.

<img width="940" height="447" alt="image" src="https://github.com/user-attachments/assets/d85bc8e4-de1c-41cd-9782-5d530aed33a7" />


### Step 8 - Associating the Public Subnet

Associated the public subnet with the public route table so that the subnet could use the configured Internet Gateway route.

<img width="940" height="445" alt="image" src="https://github.com/user-attachments/assets/4da6f286-8716-4244-bdf3-e740fa56de70" />


### Step 9 - Creating a Private Route Table

Created a separate route table for the private subnet. This route table is used to control traffic from private resources.


<img width="940" height="446" alt="image" src="https://github.com/user-attachments/assets/03f67bfe-1e07-4b03-b0e1-41282bbc7139" />

### Step 10 - Creating a NAT Gateway

Created a NAT Gateway in the public subnet and allocated an Elastic IP address to it. The NAT Gateway provides outbound internet connectivity to resources in the private subnet.


<img width="940" height="451" alt="image" src="https://github.com/user-attachments/assets/9629c225-cdd4-4b02-b780-4abb2a386d63" />

### Step 11 - Configuring the Private Route Table

Added a route in the private route table with the NAT Gateway as the target. This allows private subnet resources to send internet-bound traffic through the NAT Gateway.

<img width="940" height="448" alt="image" src="https://github.com/user-attachments/assets/c0e3f87c-b167-4ad4-a644-85a1fe374259" />


### Step 12 - Associating the Private Subnet

Associated the private subnet with the private route table so that the resources inside it could use the NAT Gateway route for outbound internet connectivity.

### Step 13 - Launching a Public EC2 Instance

Created an EC2 instance inside the public subnet. This instance was used to verify public subnet connectivity and to connect to the private instance.


<img width="940" height="449" alt="image" src="https://github.com/user-attachments/assets/2a15217d-7c2c-4e5e-8fb8-0d35db776e9d" />

<img width="940" height="450" alt="image" src="https://github.com/user-attachments/assets/829480ab-dee9-4b3a-bbe9-7616a6808343" />


### Step 14 - Connecting to the Public EC2 Instance

Opened Git Bash and connected to the public EC2 instance using the PEM key. After successful connection, the Ubuntu terminal was displayed with the private IP address 10.0.0.124.

### Step 15 - Testing Internet Connectivity from Public EC2

Executed the ping google.com command from the public EC2 instance. The successful response confirmed that the public instance could access the internet.

**Command:**

```bash
ping google.com
```

<img width="940" height="499" alt="image" src="https://github.com/user-attachments/assets/d8c221e7-d36f-427d-a246-5e4503da43be" />

<img width="940" height="826" alt="image" src="https://github.com/user-attachments/assets/72cb0f27-92ef-4fbc-a61f-8cd3b29ed5d5" />

## 4. Key Learnings

- Learned how to connect to an AWS EC2 instance using SSH through Git Bash.
- Understood the difference between a local system and a remote Ubuntu server.
- Learned how to use a .pem key file for secure SSH authentication.
- Practiced executing Linux commands on an EC2 instance.
- Understood how to verify files and directories using Linux commands.
- Learned the importance of keeping private SSH key files secure.

## 5. Conclusion

In this session, I learned how to establish a secure SSH connection to an AWS EC2 instance using a PEM key file. I understood the difference between local and remote environments and practised executing Linux commands on the Ubuntu server. This practical helped me improve my understanding of remote server access and secure authentication.
