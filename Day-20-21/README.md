
# INTERNSHIP DAILY REPORT

# Day 20 & Day 21 – Jenkins Pipeline and Webhooks

**(STU-00045)**

## 1. Objective

The main objective of Day 20 and Day 21 was to understand Jenkins Pipeline Automation and GitHub Webhook Integration. The sessions focused on creating and executing Jenkins pipelines, understanding pipeline stages, and monitoring build results. I also learned how to connect GitHub with Jenkins using webhooks to trigger automated builds whenever changes are pushed to the repository.

## 2. Concepts Learned

### 1. Jenkins Pipeline

Jenkins Pipeline is an automation feature used to build, test and deploy applications. It defines a sequence of tasks that Jenkins executes automatically. It reduces manual effort and makes the software development process easier. It also helps maintain a consistent workflow.

### 2. Jenkinsfile

A Jenkinsfile is a text file that contains instructions for executing a Jenkins Pipeline. It defines the stages and steps involved in the automation process. It helps store pipeline configurations along with the project source code. Jenkins reads this file and executes the defined workflow.

### 3. Groovy

Groovy is a programming language used to write Jenkins Pipeline scripts. It provides a simple syntax for defining pipeline instructions. Using Groovy, we can specify stages, steps and commands. It helps automate different activities in the software development process.

### 4. Pipeline Stages and Steps

A Jenkins Pipeline is divided into different stages, and each stage contains steps to perform a specific task. Stages help organise the workflow into smaller sections. Each stage performs an activity such as retrieving source code, testing or building an application. This makes pipeline execution easier to understand and monitor.

### 5. Git Checkout

Git Checkout is the process of retrieving source code from a Git repository into the Jenkins workspace. It allows Jenkins to access the latest project files required for the build process. A repository URL and branch are specified during checkout. It is generally the first stage in a Jenkins Pipeline.

### 6. Maven Build Automation

Maven is a build automation and dependency management tool mainly used for Java applications. It helps compile source code, manage project dependencies and execute test cases. Maven can also package an application into a distributable format. It simplifies and automates the application build process.

### 7. Java Environment Setup

Java provides the runtime and development environment required for Java-based applications. Jenkins uses Java to execute its operations, while Java development tools help compile application source code. A properly configured Java environment is important for successful pipeline execution. Version verification helps ensure the required tools are available.

### 8. Docker and Containerization

Docker is a platform used to package applications and their dependencies into containers. Containers provide an isolated environment in which applications can run consistently. Docker makes applications easier to build, distribute and deploy. It also helps reduce differences between development and deployment environments.

### 9. Docker Image and Dockerfile

A Docker image is a packaged template containing an application and its required dependencies. A Dockerfile contains instructions used to create the image. The image can be used to create and run Docker containers. Docker images help maintain consistency when deploying applications across different environments.

### 10. Jenkins Build Logs and Troubleshooting

Jenkins provides build logs to understand the execution of pipeline stages. Stage View displays the status of each stage, while Console Output provides detailed execution information. These logs help identify errors during testing, building and deployment. Troubleshooting helps locate problems and understand the reasons for pipeline failures.

### 11. GitHub Webhooks

A GitHub Webhook is used to send automatic notifications when specific events occur in a GitHub repository. It connects GitHub with external applications such as Jenkins. When changes are pushed to a repository, GitHub sends an event notification to the configured endpoint. This helps automate the software build process.

### 12. Jenkins GitHub Integration and Build Triggers

Jenkins can be integrated with GitHub to automatically start pipeline execution when repository changes occur. Build triggers define the events that initiate a Jenkins job. By enabling the GitHub hook trigger, Jenkins can respond to webhook notifications. This reduces the need to start builds manually.

### 13. Webhook Security

Webhook security ensures that communication between GitHub and Jenkins is protected from unauthorised requests. Correct endpoint configuration and secure communication are important for reliable integration. Webhook secrets can be used to verify incoming event notifications. Proper security helps protect the automation workflow and connected systems.

## 3. Practical Implementation

### Step 1 - Opening the Jenkins Dashboard

Opened the Jenkins server in the browser and reached the Jenkins login page. This was the starting point for accessing the Jenkins environment.

<img width="940" height="471" alt="image" src="https://github.com/user-attachments/assets/69b49634-e562-4c2c-a4b7-b079c798bdc1" />


### Step 2 - Viewing the Jenkins Pipeline Dashboard

After logging in, opened the Internship-pipeline job and viewed its Stage View. The pipeline displayed stages such as Git Checkout, Build, Test and Deploy.

<img width="940" height="471" alt="image" src="https://github.com/user-attachments/assets/261ea1c5-7a29-4ed4-a7d4-d3d32eca0e7c" />

### Step 3 - Connecting the GitHub Repository

Opened the GitHub repository workshop_app and checked the repository details. The repository was used as the source code for the Jenkins pipeline.

<img width="940" height="446" alt="image" src="https://github.com/user-attachments/assets/719608f4-e6d2-40cc-a27f-e90a8a67184b" />


### Step 4 - Creating the Jenkinsfile

Created and edited the Jenkinsfile in Visual Studio Code. The file defined the pipeline stages, including Git Checkout, Test, Build and Docker Image.

**Jenkinsfile:**

```groovy
pipeline {
    agent any

    stages {
        stage("Git Checkout") {
            steps {
                git branch: 'main',
                    url: 'https://github.com/Munnuru-keerthana/workshop_app.git'
            }
        }

        stage("Test") {
            steps {
                sh "mvn clean test"
            }
        }

        stage("Build") {
            steps {
                sh "mvn clean package -DskipTests"
            }
        }

        stage("Docker Image") {
            steps {
                sh "docker build -t workshop_app:v1 ."
            }
        }
    }
}
```
<img width="940" height="676" alt="image" src="https://github.com/user-attachments/assets/7b532614-b65f-4911-9a58-5ab6f685b57f" />



### Step 5 - Configuring the Jenkins Pipeline

Opened the Jenkins job configuration and added the pipeline script. Enabled the Groovy pipeline script configuration and saved the settings.

<img width="940" height="414" alt="image" src="https://github.com/user-attachments/assets/c4760e86-f112-4763-a8af-912ba95b0ce5" />


### Step 6 - Executing the Jenkins Pipeline

Started the Jenkins pipeline and observed the execution of its stages. The Stage View showed that the Test, Build and Docker Image stages failed during this execution.

<img width="940" height="474" alt="image" src="https://github.com/user-attachments/assets/1000e532-178f-4819-9b34-b099741aa34a" />

### Step 7 - Checking the Test Stage Logs

Opened the Test stage logs to identify the reason for the failure. The log showed that the Maven command was not found in the Jenkins environment.

<img width="940" height="479" alt="image" src="https://github.com/user-attachments/assets/c6bbe91f-13aa-43ca-bb31-cdbb6a616d46" />

### Step 8 - Checking Jenkins Console Output

Opened the Jenkins Console Output to examine the pipeline execution details. Reviewed the Git checkout process and other build information.

<img width="940" height="945" alt="image" src="https://github.com/user-attachments/assets/202d34ea-9969-48a8-a141-408a6f240a28" />

### Step 9 - Installing Maven

Installed Maven in the Linux environment to provide the required build tool for the Jenkins pipeline.

**Command:**

```bash
sudo apt install maven
```
<img width="940" height="670" alt="image" src="https://github.com/user-attachments/assets/1c8228af-12d1-41ef-bd8c-953aca8a928c" />



### Step 10 - Checking Java and Installing the Required JDK

Checked the Java environment on the Jenkins server to verify the installed Java version. Initially, the Java command showed an error, so I checked the available JDK packages and attempted to install OpenJDK 25 to support the Jenkins build process.

**Commands:**

```bash
java --version
```

```bash
sudo apt install openjdk-25-jdk-headless
```

<img width="940" height="819" alt="image" src="https://github.com/user-attachments/assets/428ec177-1459-4108-8717-d293c7bbb631" />


### Step 11 - Monitoring Jenkins Pipeline and Checking Build Stages

Opened the Jenkins Stage View to monitor the pipeline execution. Observed the status and execution time of the Git Checkout, Test, Build and Docker Image stages. Some stages showed failures, which helped identify issues in the build process.

<img width="940" height="472" alt="image" src="https://github.com/user-attachments/assets/d441aa7c-eb9d-4e59-8b5c-913473ac6315" />

### Step 12 - Checking Jenkins Build Logs

Accessed the Jenkins build directory and examined the build logs to understand the pipeline execution details and identify errors.


<img width="940" height="468" alt="image" src="https://github.com/user-attachments/assets/e70cadd7-9e36-4df6-99de-dc24fa91470b" />

### Step 13 - Installing Docker

Checked whether Docker was available on the Jenkins server. Since Docker was not installed, installed the Docker package to support the Docker image creation stage in the Jenkins pipeline.

**Commands:**

```bash
docker -v
```

```bash
sudo apt install docker.io -y
```

<img width="808" height="153" alt="image" src="https://github.com/user-attachments/assets/82ad73fc-39d3-47a3-9cce-73ac8c62fda6" />


### Step 14 - Identifying the Docker Build Error

Reviewed the Jenkins Docker Image stage log and identified an error indicating that the Dockerfile could not be found in the expected Jenkins workspace location. This helped identify a problem with the Dockerfile path or build context.

<img width="940" height="471" alt="image" src="https://github.com/user-attachments/assets/80388d25-a489-44f8-9885-10a767e3b829" />

### Step 15 - Checking Jenkins User and System Accounts

Used the Linux system account information to inspect the available users and their login details on the Jenkins server. This helped understand the system user configuration.

**Command:**

```bash
getent passwd
```


<img width="911" height="766" alt="image" src="https://github.com/user-attachments/assets/1f320e59-3fe4-4f8e-8b07-addc825c3afa" />

### Step 16 - Checking Jenkins Directories and Build Files

Checked the Jenkins user groups and explored the Jenkins directories. Inspected the job folder and build files to understand where Jenkins stores pipeline execution records and logs.

**Commands:**

```bash
groups jenkins
```

```bash
sudo newgrp docker
```

```bash
cd /var/lib/jenkins/jobs/Internship-pipeline
```

```bash
ls
```

```bash
cd builds
```

```bash
ls
```

```bash
cat log
```

<img width="940" height="673" alt="image" src="https://github.com/user-attachments/assets/74226eb6-01fc-4277-873e-36e4bb0b037f" />


### Step 17 - Reviewing Jenkins Pipeline Build Output

Reviewed the Jenkins pipeline console output after execution. Checked the completion information and pipeline stage messages to understand the build execution result.

<img width="940" height="529" alt="image" src="https://github.com/user-attachments/assets/2faa4f41-e23d-41c5-9525-573bf0ab8b12" />


### Step 18 - Checking Docker Images and Jenkins Directories

Listed the available Docker images and explored the Jenkins directories to understand the workspace and build environment.

**Commands:**

```bash
sudo docker images
```

```bash
cd /var/lib/jenkins
```

<img width="939" height="518" alt="image" src="https://github.com/user-attachments/assets/285ede9c-68a0-40e0-ad03-39b9cd770ae0" />


### Step 19 - Reviewing GitHub Repository Settings

Opened the GitHub repository settings and navigated to the Webhooks section as part of the Jenkins integration process.

<img width="940" height="451" alt="image" src="https://github.com/user-attachments/assets/b2e55f99-5d8d-4679-9187-8972e0b20e2d" />


### Step 20 - Configuring GitHub Webhook

Entered the Jenkins Payload URL and selected JSON as the content type. Configured the webhook to receive repository events from GitHub.

<img width="940" height="452" alt="image" src="https://github.com/user-attachments/assets/98d27ce5-1db2-4229-87c3-2dd4f068b70f" />


### Step 21 - Verifying GitHub Webhook Delivery

Checked the GitHub Webhooks page and reviewed the configured webhook. Observed the successful delivery status, confirming communication between GitHub and Jenkins.


<img width="940" height="448" alt="image" src="https://github.com/user-attachments/assets/5161bf92-9d75-4a2d-956e-547da5f07fce" />

### Step 22 - Enabling GitHub Hook Trigger in Jenkins

Opened the Jenkins job configuration and enabled the GitHub hook trigger for GITScm polling option to support automatic build triggering.

<img width="940" height="478" alt="image" src="https://github.com/user-attachments/assets/ffd67058-df36-409d-b006-2a07bdf9555e" />


### Step 23 - Configuring Jenkins Build Retention

Enabled the Discard Old Builds option in Jenkins and configured the maximum number of build records to keep as 3. This helps manage stored build history.


<img width="940" height="475" alt="image" src="https://github.com/user-attachments/assets/425789fe-d501-47e7-92cf-d9208adae889" />

### Step 24 - Updating the Jenkins Pipeline

Updated the Jenkins pipeline script by adding a Docker Deploy stage. This stage is used to run the application using the Docker image created during the pipeline execution.

**Docker Deploy Stage:**

```groovy
stage("Docker Deploy") {
    steps {
        sh "docker run -d -p 8081:8081 --name workshop_app workshop_app:v1"
    }
}
```
<img width="940" height="477" alt="image" src="https://github.com/user-attachments/assets/44180561-73f9-4f37-a192-878597d44b63" />


### Step 25 - Listing and Removing Docker Images

Listed the available Docker images and removed the application image named workshop_app:v1. Checked the image list again after removal.

**Commands:**

```bash
sudo docker images
```

```bash
sudo docker rmi workshop_app:v1
```

```bash
sudo docker images
```

<img width="940" height="302" alt="image" src="https://github.com/user-attachments/assets/31774360-7003-46b5-a885-4d97e35346d6" />


### Step 26 - Monitoring Jenkins Pipeline Execution

Opened the Jenkins Stage View and monitored the execution status of Git Checkout, Test, Build, Docker Image and Docker Deploy stages.

<img width="940" height="471" alt="image" src="https://github.com/user-attachments/assets/a6558ebf-a173-4060-9086-b1c3dc80a9d1" />


### Step 27 - Checking Docker Container Status

Used the Docker process list to check the running application container and its port mapping.

**Command:**

```bash
sudo docker ps
```


<img width="940" height="50" alt="image" src="https://github.com/user-attachments/assets/a5908c4e-0914-46a5-8d8f-d30e7faba649" />

### Step 28 - Configuring AWS Security Group

Opened the AWS EC2 Security Group inbound rules and configured the required application port to allow access to the deployed application.
<img width="940" height="443" alt="image" src="https://github.com/user-attachments/assets/258d4573-ed7e-44e3-b46b-20a080f7b640" />



### Step 29 - Verifying the Deployed Application

Opened the Jenkins pipeline and verified the deployment process. Reviewed the Stage View to check the execution status of the pipeline stages and confirm the application deployment.
<img width="940" height="471" alt="image" src="https://github.com/user-attachments/assets/9e05da91-853f-4057-8c9c-e15beb79bd60" />



## 4. Conclusion

The Jenkins CI/CD pipeline was successfully configured to automate the software development process. GitHub integration was established, Maven was used for testing and building the application, and Docker was configured for container image creation and deployment. Docker permission issues were identified and resolved by granting the Jenkins user access to Docker. This practical helped in understanding how Jenkins, GitHub, Maven, and Docker work together to automate application build and deployment processes.
