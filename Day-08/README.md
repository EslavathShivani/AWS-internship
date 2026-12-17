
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

![Step 1 - EC2 Dashboard](images/Screenshot-01.png)

- Selected the required large instance type as instructed during the session.
- Configured the key pair and network settings.

![Step 1 - Instance Configuration](images/Screenshot-02.png)

- Reviewed the configuration and launched the EC2 instance.
- Checked the EC2 dashboard to verify that the instance was running.

![Step 1 - Successful EC2 Instance Launch](images/Screenshot-03.png)

### Step 2 - Connecting to EC2 Using Git Bash

- Opened Git Bash on the local system.
- Navigated to the location where the EC2 key pair file was saved.
- Used SSH to establish a connection with the EC2 instance.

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

![Step 2 - Successful SSH Connection](images/Screenshot-05.png)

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

![Step 3 - Accessing Application Folder](images/Screenshot-06.png)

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

![Step 4 - Installing Maven](images/Screenshot-07.png)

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

![Step 5 - Maven Build Success](images/Screenshot-08.png)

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

![Step 6 - Running Spring Boot Application](images/Screenshot-09.png)

### Step 7 - Configuring EC2 Inbound Rules

- Returned to the AWS EC2 dashboard.
- Opened the Security Groups section associated with the instance.
- Navigated to the Inbound Rules tab and selected Edit Inbound Rules.
- Added a new custom TCP rule for the Spring Boot application port.

![Step 7 - Opening Security Groups](images/Screenshot-10.png)

![Step 7 - Inbound Rules](images/Screenshot-11.png)

**Security Group Configuration:**

| Setting | Value |
|---|---|
| Type | Custom TCP |
| Protocol | TCP |
| Port Range | 8081 (application port) |
| Source | As configured in the practical |

![Step 7 - Adding Custom TCP Rule](images/Screenshot-12.png)

- Saved the inbound rule to allow access to the application through the configured port.

![Step 7 - Saving Inbound Rules](images/Screenshot-13.png)

### Step 8 - Accessing the Application Through Chrome

- Copied the public IPv4 address of the EC2 instance.
- Opened Google Chrome and entered the instance's public IP address along with the application port.
- Verified that the Spring Boot registration application opened successfully.

**Application URL Format:**

```text
http://<EC2-PUBLIC-IP>:8081
```

![Step 8 - EC2 Public IP Address](images/Screenshot-14.png)

![Step 8 - Spring Boot Application in Chrome](images/Screenshot-15.png)

### Step 9 - Testing Course Registration

- Opened the registration page in the browser.
- Entered the required course registration details.
- Submitted the registration form.
- Verified that the registration confirmation page was displayed successfully.

![Step 9 - Course Registration Page](images/Screenshot-16.png)

![Step 9 - Registration Confirmation](images/Screenshot-17.png)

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
