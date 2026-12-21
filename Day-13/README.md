
# INTERNSHIP DAILY REPORT

# Day 13 – SonarQube: Code Quality Analysis

**(STU-00045)**

## 1. AIM

To understand and perform code quality analysis using SonarQube, identify bugs, security vulnerabilities, code smells, and duplicate code, and evaluate software quality using Quality Gates.

## 2. Objectives

- To understand SonarQube and its role in code quality analysis.
- To learn the difference between SAST and DAST.
- To identify security vulnerabilities, bugs, and code smells.
- To understand code duplication, Security Hotspots, and Code Coverage.
- To learn how to configure and use SonarQube for project analysis.
- To understand Quality Gates and ensure software quality standards.

## 3. Concepts Learned

### 1. Introduction

SonarQube is a code quality analysis platform used for continuous inspection of source code. It helps developers identify vulnerabilities, weaknesses, bugs, code duplication, and maintainability issues in applications.

SonarQube performs static code analysis and generates a detailed report through a web-based dashboard. It helps developers maintain coding standards and improve the reliability, security, and maintainability of software applications.

### 2. Types Of Application Security Testing

There are two important types of application security testing:

**1. SAST (Static Application Security Testing):**

- Analyses the source code without executing the application.
- Identifies security vulnerabilities and weaknesses in the code.
- Helps detect problems during the development stage.
- SonarQube supports static code analysis.

**2. DAST (Dynamic Application Security Testing):**

- Tests an application while it is running.
- Interacts with the running application to identify security weaknesses.
- Helps identify vulnerabilities that appear during execution.

### 3. Features Of SonarQube

SonarQube provides different features to evaluate the quality of source code.

**1. Security (Vulnerabilities)**

- Identifies security weaknesses in the application.
- Detects potential vulnerabilities related to SQL injection, password handling, and encryption.
- Helps developers improve application security.

**2. Reliability (Bugs)**

- Identifies bugs that may cause incorrect application behaviour.
- Helps detect problems before deploying the application into production.
- Improves the stability and reliability of software.

**3. Maintainability (Code Smells)**

- Identifies poorly written or unnecessarily complex code.
- Helps improve code readability and maintainability.
- Makes future modifications easier.

**4. Duplications**

- Identifies repeated blocks of code in the project.
- Helps reduce unnecessary code repetition.
- Improves code organization and maintainability.

**5. Security Hotspots**

- Identifies code sections that require security review.
- Requires human examination to determine whether the code introduces an actual security risk.
- Helps developers make appropriate security decisions.

**6. Code Coverage**

- Measures how much of the source code is executed by automated tests.
- Helps identify untested sections of the application.
- JaCoCo is commonly used to measure Java code coverage, along with JUnit tests.

### 4. Quality Gate

A Quality Gate is a set of predefined rules and conditions used to evaluate the quality of a software project.

- Developers configure quality conditions for the project.
- SonarQube checks the analysis results against these conditions.
- If all required conditions are satisfied, the Quality Gate passes.
- If the conditions are not satisfied, the Quality Gate fails.
- It helps ensure that code meets the required quality standards before deployment.

## 3. Practical Implementation

### Step 1 - Start the EC2 Instance and Configure the Inbound Rule

- Opened the AWS EC2 console.
- Started the EC2 instance.
- Opened the security group's inbound rules.
- Added a new inbound rule for port 9000.
- Port 9000 is used to access the SonarQube web interface.

<img width="940" height="431" alt="image" src="https://github.com/user-attachments/assets/d50cb2d1-319a-4762-a84d-ec6b86d36273" />
<img width="940" height="446" alt="image" src="https://github.com/user-attachments/assets/7f36936c-008d-4e90-bbef-e6d9be7e4c26" />
>


### Step 2 - Access SonarQube on Docker Hub

- Opened Docker Hub and searched for the SonarQube image.
- Opened the SonarQube repository.
- Viewed the available configuration instructions.

**Docker Command:**

```bash
docker run --name sonarqube-custom -p 9000:9000 sonarqube:community
```

<img width="940" height="451" alt="image" src="https://github.com/user-attachments/assets/40de9eb3-34fa-4128-b5b3-a3c4768bbfda" />

<img width="940" height="224" alt="image" src="https://github.com/user-attachments/assets/a9c90ac4-27e3-4091-bad6-bdf06f1cd366" />

### Step 3 - Configure SonarQube Using GitHub

- Opened GitHub.
- Copied the SonarQube configuration from Docker Hub.
- Pasted the configuration into the GitHub project.
- Encountered a configuration conflict while setting up SonarQube.

<img width="940" height="259" alt="image" src="https://github.com/user-attachments/assets/f135629a-96a3-4ff8-a0e3-70094e51402f" />
<img width="940" height="112" alt="image" src="https://github.com/user-attachments/assets/ecf35f9f-3944-4998-bbf7-8d3ec9ce9e33" />


### Step 4 - Access the SonarQube Dashboard

- Opened Google Chrome.
- Refreshed the SonarQube web address using the EC2 public IP address and port 9000.
- Accessed the SonarQube dashboard.

**URL:**

```text
http://<EC2-PUBLIC-IP>:9000
```

<img width="940" height="499" alt="image" src="https://github.com/user-attachments/assets/06b8d8b8-36f2-44bc-8aa1-edcca4bc800f" />


### Step 5 - Log in to SonarQube

- Opened the SonarQube login page.
- Entered the default username admin.
- Entered the default password admin.

<img width="940" height="499" alt="image" src="https://github.com/user-attachments/assets/b33f13ee-e73b-4c31-8e43-a85155426c53" />


### Step 6 - Change the Default Password

- After logging in, SonarQube prompted for a password change.
- Entered a new password.
- Saved the updated password to continue using the dashboard.
- After that, the projects dashboard was displayed.

<img width="940" height="443" alt="image" src="https://github.com/user-attachments/assets/e79295ca-4528-4201-93a7-a04b6da7ed3e" />
<img width="940" height="499" alt="image" src="https://github.com/user-attachments/assets/206546df-743d-44f9-b47f-4fbf14cf9b05" />

### Step 7 - Generating a SonarQube Authentication Token

The Security section in SonarQube was opened and a new token was generated. This token is used by Maven to authenticate the analysis request with the SonarQube server.

The token should be copied securely when it is generated and must not be shared in screenshots or source files.


<img width="940" height="449" alt="image" src="https://github.com/user-attachments/assets/4804ee40-5cb9-4894-bdc4-d28e761161db" />

### Step 8 - Configuring the SonarQube URL and Running Maven Analysis

The SonarQube server address was stored in an environment variable. The authentication token was entered through hidden terminal input and checked without printing the full token. The terminal then moved into the workshop_app directory and started the Maven build and SonarQube analysis.

**Commands:**

```bash
export SONAR_HOST_URL="http://<EC2-PUBLIC-IP>:9000"

read -s -p "Enter SonarQube Token: " SONAR_TOKEN

if [ -n "$SONAR_TOKEN" ]; then

     echo "Token configured successfully"

else

     echo "Token not configured"

fi

cd ~/workshop_app
```

<img width="940" height="179" alt="image" src="https://github.com/user-attachments/assets/e32be1bd-34e9-4f05-a5d8-d6c3afe2ef44" />


### Step 9 - Identifying Code Quality Issues

SonarQube detected two security-related code issues during the initial analysis. One issue was related to the use of a weak TLS protocol, and the other was related to a dynamically formatted SQL query.

<img width="940" height="444" alt="image" src="https://github.com/user-attachments/assets/d3c53a83-d458-4994-ba77-a702fc939ea0" />


### Step 10 - Copy the Issue Address and Open It in Nano Editor

- Copied the issue address from SonarQube.
- Opened the corresponding Java file in the Nano editor.
- Corrected the issue in the Nano editor and saved the file.
- Followed the same procedure for all the identified issues.

**Command:**

```bash
cd ~/workshop_app
```

**Command:**

```bash
nano src/main/java/com/workshop/registration/config/PartnerApiConfig.java
```
<img width="940" height="159" alt="image" src="https://github.com/user-attachments/assets/658d8805-8a19-40f1-8ed6-7f026835c7cd" />

<img width="940" height="213" alt="image" src="https://github.com/user-attachments/assets/c12c35ea-ac34-41ab-b0b4-777af78780b0" />


## 4. Key Learnings

- Learned the importance of SonarQube in continuous code quality analysis.
- Understood the difference between SAST (Static Application Security Testing) and DAST (Dynamic Application Security Testing).
- Learned to identify security vulnerabilities, bugs, and code smells in source code.
- Understood the six major features of SonarQube: Security, Reliability, Maintainability, Duplications, Security Hotspots, and Code Coverage.

## 5. Conclusion

Through this practical session, I learned how to set up SonarQube using Docker on an AWS EC2 instance. I configured the required inbound port, accessed the SonarQube dashboard and completed the initial login and password setup. I also explored the Issues section and observed the code quality issues identified by SonarQube. This session helped me understand the importance of static code analysis in improving software quality and maintainability.
