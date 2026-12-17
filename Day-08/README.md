
# INTERNSHIP DAILY REPORT

# DAY 8 – SPRING BOOT APPLICATION DEPLOYMENT ON EC2

**(STU-00045)**

## 1. Objectives

- To understand the concept and importance of application deployment.
- To learn how to deploy a Spring Boot Java application on an AWS EC2 instance.
- To understand the role of Java, Spring Boot, Maven, JAR files, SSH and SCP in application deployment.
- To learn how to build a Spring Boot project and generate an executable JAR file using Maven.
- To understand how to configure application ports and EC2 security group inbound rules.
- To learn how to transfer application files to a remote EC2 server and execute the application.

## 2. Concepts Learned

- **Application Deployment:** Learned how to make an application available on a server or cloud environment so that users can access it.

- **Spring Boot Framework:** Understood how Spring Boot simplifies Java application development using built-in configurations and an embedded Tomcat server.

- **Maven Build Tool:** Learned how Maven manages project dependencies, compiles source code, runs configured tests and packages the application.

- **JAR File:** Understood that an executable JAR file contains the application components required to run a Spring Boot application.

- **AWS EC2:** Learned how EC2 provides a virtual server for hosting and running applications in the cloud.

- **SSH and SCP:** Understood how SSH provides secure remote access to an EC2 instance and SCP is used to transfer files between systems.

- **Application Port Configuration:** Learned how to configure the application port using the application properties file.

- **Security Group Configuration:** Understood how EC2 security groups control incoming and outgoing network traffic through firewall rules.

- **Application Testing:** Learned how to verify application availability using a browser or command-line tools after deployment.

- **Deployment Workflow:** Understood the overall process of preparing, building, transferring, starting and testing a Spring Boot application on AWS EC2.

## 3. Practical Implementation

### Step 1 - Launching an EC2 Instance

- Opened the AWS Management Console and navigated to the EC2 service.
- Selected Launch Instance to create a new virtual server.
- Entered the instance name and selected the required Amazon Machine Image.


<img width="940" height="460" alt="image" src="https://github.com/user-attachments/assets/5d109d27-5e4e-47ff-b973-2188589e2050" />

- Selected the required large instance type as instructed during the session.
- Configured the key pair and network settings.

<img width="940" height="451" alt="image" src="https://github.com/user-attachments/assets/99ab7e6c-4e2f-469e-a7b9-4ff0352185a6" />


- Reviewed the configuration and launched the EC2 instance.
- Checked the EC2 dashboard to verify that the instance was running.


<img width="940" height="406" alt="image" src="https://github.com/user-attachments/assets/5ea3bf67-3013-4677-9e12-fd1bb3224361" />
<img width="940" height="430" alt="image" src="https://github.com/user-attachments/assets/af2459f7-2b30-4c64-9351-fbfa5411ff71" />
<img width="940" height="431" alt="image" src="https://github.com/user-attachments/assets/9a04cf3a-207e-4f92-a285-ab5c034f4f17" />


### Step 2 - Connecting to EC2 Using Git Bash

- Opened Git Bash on the local system.
- Navigated to the location where the EC2 key pair file was saved.
- Used SSH to establish a connection with the EC2 instance.
<img width="940" height="453" alt="image" src="https://github.com/user-attachments/assets/92fe09b6-b556-40dc-b189-96a797a85f9f" />
**Commands:**

```bash
cd ~/Downloads/AWS-Internship
```

```bash
chmod 400 key1.pem
```

```bash
ssh -i "key1.pem" ubuntu@<EC2-PUBLIC-DNS>
```

![Step 2 - EC2 Instance Details](images/Screenshot-04.png)

- Verified that the connection was successful and accessed the remote server terminal.

<img width="940" height="453" alt="image" src="https://github.com/user-attachments/assets/cf286719-11db-47b7-a194-a79ec43f44dc" />



### Step 3 - Accessing the Application Folder

- Navigated to the application directory using the following commands.
- Cloned the Spring Boot project from GitHub.
- Checked the project files and verified the Java installation.

**Command 1 - Cloning the GitHub Repository:**

```bash
git clone https://github.com/chethan-vinayak/workshop_app.git
```

**Command 2 - Listing the Files:**

```bash
ls
```

**Command 3 - Accessing the Application Folder:**

```bash
cd workshop_app/
```

**Command 4 - Listing Project Files:**

```bash
ls
```

**Command 5 - Checking Java Version:**

```bash
java --version
```

**Command 6 - Updating Package Information:**

```bash
sudo apt update
```

<img width="940" height="478" alt="image" src="https://github.com/user-attachments/assets/bc690cc8-243b-4ab4-ae23-94f75c33738a" />

### Step 4 - Installing Maven

- Checked whether Maven was available in the EC2 environment.
- Installed Maven and verified its installation.
- Executed the Maven clean and build command to prepare the project.

**Command 1 - Installing Maven:**

```bash
sudo apt install maven
```

**Command 2 - Checking Maven Version:**

```bash
mvn -version
```

**Command 3 - Cleaning and Building the Project:**

```bash
mvn clean package
```

<img width="940" height="478" alt="image" src="https://github.com/user-attachments/assets/cff0d893-0c67-4d25-be94-0109400f3a18" />


### Step 5 - Building the Spring Boot Application

- Maven processed the project dependencies and compiled the application.
- Waited for the build process to finish and verified the BUILD SUCCESS message.
- The executable JAR file was generated inside the target directory.

**Command - Building the Application:**

```bash
mvn clean package
```

**Command - Checking the Generated Files:**

```bash
ls target/
```

<img width="940" height="499" alt="image" src="https://github.com/user-attachments/assets/0a739c40-cc34-457e-8a9c-e021058ec61b" />


### Step 6 - Running the Application

- Navigated to the target directory using the following command.

**Command 1 - Accessing the Target Directory:**

```bash
cd target
```

- Located the generated application JAR file named workshop-app.jar.
- Started the application using the following command.

**Command 2 - Running the Spring Boot Application:**

```bash
java -jar workshop-app.jar
```

- Observed the Spring Boot startup messages in the terminal.
- Verified that the embedded Tomcat server started successfully and the application was running.

<img width="940" height="484" alt="image" src="https://github.com/user-attachments/assets/f6f3564e-adf2-48bc-9300-2a11917eaf3f" />


### Step 7 - Configuring EC2 Inbound Rules

- Returned to the AWS EC2 dashboard.
- Opened the Security Groups section associated with the instance.
- Navigated to the Inbound Rules tab and selected Edit Inbound Rules.
- Added a new custom TCP rule for the Spring Boot application port.

<img width="940" height="363" alt="image" src="https://github.com/user-attachments/assets/c0244528-3d47-4b22-bde7-8f13cd0cf1a0" />

<img width="940" height="340" alt="image" src="https://github.com/user-attachments/assets/7f87f6a3-ccb2-4dd1-93f5-2364382ed190" />
<img width="940" height="330" alt="image" src="https://github.com/user-attachments/assets/a12c0fa8-c169-4466-bf7c-1059634dbafb" />

**Security Group Configuration:**

| Setting | Value |
|---|---|
| Type | Custom TCP |
| Protocol | TCP |
| Port Range | 8081 (application port) |
| Source | As configured in the practical |

<img width="940" height="384" alt="image" src="https://github.com/user-attachments/assets/45166a85-c927-4653-a5c4-bf2b291cbe28" />


- Saved the inbound rule to allow access to the application through the configured port.

<img width="940" height="370" alt="image" src="https://github.com/user-attachments/assets/ed5fda84-8cc9-41c4-87b3-83b5ae1cb903" />


### Step 8 - Accessing the Application Through Chrome

- Copied the public IPv4 address of the EC2 instance.
- Opened Google Chrome and entered the instance's public IP address along with the application port.
- Verified that the Spring Boot registration application opened successfully.

**Application URL Format:**

```text
http://<EC2-PUBLIC-IP>:8081
```

<img width="940" height="370" alt="image" src="https://github.com/user-attachments/assets/dc6ff432-da17-4730-ac54-ff5c9e795fdc" />


<img width="940" height="486" alt="image" src="https://github.com/user-attachments/assets/059af250-be93-421f-a82d-bf375d65ebbf" />


### Step 9 - Testing Course Registration

- Opened the registration page in the browser.
- Entered the required course registration details.
- Submitted the registration form.
- Verified that the registration confirmation page was displayed successfully.

<img width="940" height="429" alt="image" src="https://github.com/user-attachments/assets/aced7c0c-3c38-41d8-a807-23d616cff317" />


## 4. Learning Outcomes

- Learned how to launch and connect to an AWS EC2 instance.
- Practiced connecting to a remote server using Git Bash and SSH.
- Understood Java and Maven installation and verification.
- Learned how to clone and access a Spring Boot project from GitHub.
- Practiced building and executing a Spring Boot application using Maven.
- Explored the startup of the embedded Apache Tomcat server.
- Learned how to configure EC2 security group inbound rules for application access.
- Successfully accessed and tested the application through Google Chrome.

## 5. Conclusion

The Day 8 session provided practical experience in deploying a Spring Boot application on AWS EC2. I learned how to connect to a cloud instance using Git Bash, install and configure Java and Maven, obtain the application source code, and execute the application using Maven. I also learned how to configure EC2 security group inbound rules to allow application access through a web browser. This practical helped me understand the complete application deployment process using Spring Boot, Maven and AWS EC2.
