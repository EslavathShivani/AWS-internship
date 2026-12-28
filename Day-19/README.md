
# INTERNSHIP DAILY REPORT

# Day 19 – Jenkins Installation, Setup and Pipeline

**(STU-00045)**

## 1. Objective

To understand how Jenkins is installed and configured on an Ubuntu cloud server and how it is used to automate software development tasks.

The session focused on preparing an AWS EC2 instance, connecting through SSH, installing the required Java runtime, completing Jenkins setup, exploring plugins, and creating and executing a basic Jenkins pipeline using a Jenkinsfile.

## 2. Concepts Learned

### 1. Introduction to Jenkins

Jenkins is an open-source automation server used to automate software building, testing and deployment activities.

- Reduces repetitive manual work.
- Saves time during software development.
- Helps automate build and testing processes.
- Supports Continuous Integration and Continuous Delivery.
- Integrates with tools such as Git, GitHub, Maven, Docker and SonarQube.

### 2. AWS EC2 and Ubuntu

Amazon EC2 provides virtual servers in the cloud.

- EC2 instances are used to host applications and services.
- Ubuntu is a Linux-based operating system.
- Jenkins can be installed and operated on an Ubuntu EC2 instance.
- Security groups control network access to the instance.

### 3. SSH Connection (SSH stands for Secure Shell)

- It is used to connect securely to remote Linux servers.
- A private key file is used for authentication.
- It allows users to execute Linux commands remotely.

### 4. Java Runtime

Jenkins requires Java to run.

- Java provides the runtime environment for Jenkins.
- The required Java version must be installed before running Jenkins.
- Java installation can be verified using terminal commands.

### 5. Jenkins Service

Jenkins runs as a service on the Ubuntu server.

- It can be started and stopped using system commands.
- Its status can be checked to verify whether it is running.
- Jenkins provides a web-based interface through a browser.

### 6. Jenkins Initial Setup

The initial setup includes:

- Unlocking Jenkins using the initial administrator password.
- Installing suggested plugins.
- Creating the first administrator user.
- Configuring the Jenkins URL.
- Completing the initial setup process.

### 7. Jenkins Dashboard and Plugins

The Jenkins dashboard is the main interface used to manage jobs and pipelines.

Plugins are additional components that extend Jenkins functionality.

Common plugins include:

- Git Plugin
- GitHub Plugin
- Pipeline Plugin
- Maven Integration Plugin
- Docker Pipeline Plugin

### 8. Jenkins Pipeline

A Jenkins pipeline is a sequence of automated steps used to build, test and deploy applications.

A pipeline is divided into different stages.

Each stage performs a particular task in the software development process.

### 9. Jenkinsfile

A Jenkinsfile is a text file that contains instructions for executing a Jenkins pipeline.

Jenkins Pipeline uses Groovy-based syntax.

Important Jenkinsfile keywords:

- **pipeline** – Defines the complete pipeline.
- **agent** – Specifies where the pipeline should run.
- **stages** – Contains all pipeline stages.
- **stage** – Defines an individual stage.
- **steps** – Contains the commands or actions performed inside a stage.
- **echo** – Displays a message in the build console.

Basic Jenkinsfile used in the practical:

```groovy
pipeline {

    agent any

    stages {

        stage("Git Checkout") {
            steps {
                echo "Git Checkout"
            }
        }

        stage("Build") {
            steps {
                echo "Build success"
            }
        }

        stage("Test") {
            steps {
                echo "Test success"
            }
        }

        stage("Deploy") {
            steps {
                echo "Deploy success"
            }
        }

    }

}
```

**Pipeline Stages:**

1. Git Checkout – Gets the source code.
2. Build – Builds the application.
3. Test – Performs testing.
4. Deploy – Represents the deployment stage.

### 10. Build Logs and Stage Results

- Console output displays messages generated during pipeline execution.
- Stage View displays the status of individual pipeline stages.
- Build results help identify successful and failed stages.
- Logs help developers identify and troubleshoot errors.

## 3. Practical Implementation

### Step 1 - Launching the EC2 Instance

We started the EC2 instance creation process by entering an instance name and selecting the Ubuntu Amazon Machine Image (AMI) for the Jenkins server.

<img width="940" height="448" alt="image" src="https://github.com/user-attachments/assets/8b95be41-e87f-4c17-b5d4-54cd104da563" />

### Step 2 - Selecting the EC2 Instance Type and Key Pair

We selected the required EC2 instance type and configured a key pair for secure SSH access to the instance.

<img width="940" height="233" alt="image" src="https://github.com/user-attachments/assets/5c096033-ee59-4218-996f-4f6a20866d45" />


### Step 3 - Configuring Security Group and Storage

We reviewed the security group settings and storage configuration required for the Jenkins server. The inbound rules were configured to allow the required network connections.

<img width="940" height="499" alt="image" src="https://github.com/user-attachments/assets/f7834a76-112e-40b6-912d-aa7150ce09bb" />


### Step 4 - Connecting to the Ubuntu EC2 Instance Through SSH

We opened Git Bash and changed to the Downloads folder where the private key file was available.

**Command:**

```bash
ssh -i "k.pem" ubuntu@<EC2-PUBLIC-DNS>
```

We connected to the Ubuntu EC2 instance using SSH and the private key file.

<img width="940" height="664" alt="image" src="https://github.com/user-attachments/assets/a636a557-62a3-4eaa-9b8d-0096ce42f5c0" />

### Step 5 - Setting the Jenkins Server Hostname

We configured the hostname of the Ubuntu server as JenkinsMaster.

**Commands:**

```bash
sudo hostnamectl set-hostname JenkinsMaster
```

```bash
exit
```

After changing the hostname, we reconnected to the EC2 instance using SSH.

```bash
ssh -i "k.pem" ubuntu@<EC2-PUBLIC-DNS>
```

This helped us verify the updated hostname.

<img width="940" height="784" alt="image" src="https://github.com/user-attachments/assets/7634baad-9afb-4985-a5ad-c7367a75b877" />


### Step 6 - Updating Ubuntu Package Lists

We updated the Ubuntu package lists before installing the required software.

**Command:**

```bash
sudo apt update
```

This command retrieves the latest package information from the configured repositories.

<img width="940" height="799" alt="image" src="https://github.com/user-attachments/assets/00db8773-6aa2-4598-9d8c-b6d81b3ff536" />

### Step 7 - Checking and Installing Java

We checked the Java environment and installed the required Java runtime.

**Commands:**

```bash
java -v
```

```bash
sudo apt install openjdk-25-jre-headless
```

Java provides the runtime environment required to execute Jenkins.

<img width="940" height="600" alt="image" src="https://github.com/user-attachments/assets/b77c7352-03f1-4f85-abdd-a758b2c7d843" />

### Step 8 - Installing Jenkins and Verifying the Jenkins Service Status

We checked the Jenkins service status to verify whether Jenkins was running successfully on the Ubuntu EC2 instance.

**Commands:**

```bash
sudo apt install jenkins -y
```

```bash
sudo systemctl enable jenkins
```

```bash
sudo systemctl start jenkins
```

```bash
sudo systemctl status jenkins
```

The service status helped us check the availability of Jenkins.

<img width="940" height="872" alt="image" src="https://github.com/user-attachments/assets/2e2078c9-ce5d-41f5-8e77-b477314a8e4b" />


### Step 9 - Retrieving the Initial Administrator Password

**Commands:**

```bash
cd /var/lib/jenkins
```

```bash
sudo su
```

```bash
cd secrets
```

```bash
ls -la
```

```bash
cat /var/lib/jenkins/secrets/initialAdminPassword
```

Accessed the Jenkins secrets directory and retrieved the initial administrator password required to unlock the Jenkins web interface during the initial setup.

<img width="940" height="556" alt="image" src="https://github.com/user-attachments/assets/501c489a-cdd6-4ea7-90c7-736305ab2942" />


### Step 10 - Unlocking Jenkins

We opened the Jenkins web interface and entered the initial administrator password to unlock Jenkins and continue the setup process.

<img width="940" height="499" alt="image" src="https://github.com/user-attachments/assets/7ee8c105-dad6-43f9-9945-66f5d9273dc1" />


### Step 11 - Choosing the Suggested Plugins Installation Option

We selected the option to install suggested Jenkins plugins. This allowed Jenkins to install commonly used plugins required for its basic functionality.

<img width="940" height="473" alt="image" src="https://github.com/user-attachments/assets/1051352c-62da-4857-b963-c3425f44d865" />


### Step 12 - Creating the First Jenkins Administrator User

We entered the administrator account details to create the first Jenkins user. This account can be used to manage Jenkins and its configurations.

<img width="940" height="476" alt="image" src="https://github.com/user-attachments/assets/8095848f-a7fb-4fed-b8c7-2ab761c761d9" />


### Step 13 - Configuring the Jenkins Instance URL

We reviewed and configured the Jenkins URL used to access the Jenkins server through a web browser.

<img width="940" height="474" alt="image" src="https://github.com/user-attachments/assets/72cdd3db-e3fc-43ef-9d20-10eb7ed5f2aa" />


### Step 14 - Completing the Jenkins Initial Setup

After completing the configuration steps, we finished the Jenkins setup process.

<img width="940" height="473" alt="image" src="https://github.com/user-attachments/assets/e33fa187-53df-4257-9277-18d8aacff1b3" />


### Step 15 - Opening the Jenkins Dashboard

The Jenkins dashboard was displayed after completing the initial setup. This confirmed that Jenkins was ready to use.

<img width="940" height="502" alt="image" src="https://github.com/user-attachments/assets/75227138-026c-4474-b5ca-05d7866a3c59" />


### Step 16 - Opening Manage Jenkins

We opened the Manage Jenkins section to explore the administrative settings and configuration options available in Jenkins.

<img width="940" height="473" alt="image" src="https://github.com/user-attachments/assets/470daeab-2113-46d2-a8c7-9714acacdd44" />

### Step 17 - Exploring the Jenkins Plugin Manager

We opened the Plugin Manager and explored the available plugins that can extend Jenkins functionality and integrate it with other DevOps tools.

<img width="940" height="474" alt="image" src="https://github.com/user-attachments/assets/c3e0af11-01a6-4adc-b3b2-8318486dac11" />


### Step 18 - Creating a New Jenkins Pipeline Item

We started creating a new Jenkins item and selected the Pipeline project type to define an automated workflow.

<img width="940" height="472" alt="image" src="https://github.com/user-attachments/assets/358ddc04-00be-45eb-aa3a-31560a1f3984" />


### Step 19 - Writing the Jenkinsfile in Visual Studio Code

We used Visual Studio Code to write the Jenkinsfile. It contains the pipeline definition with four stages: Git Checkout, Build, Test and Deploy.

**Jenkinsfile:**

```groovy
pipeline {

    agent any

    stages {

        stage("Git Checkout") {
            steps {
                echo "Git Checkout"
            }
        }

        stage("Build") {
            steps {
                echo "Build success"
            }
        }

        stage("Test") {
            steps {
                echo "Test success"
            }
        }

        stage("Deploy") {
            steps {
                echo "Deploy success"
            }
        }

    }

}
```
<img width="897" height="1020" alt="image" src="https://github.com/user-attachments/assets/189ef9bd-a6c7-4360-89fb-bbdeac8c7de8" />




### Step 20 - Configuring the Pipeline Script in Jenkins

We configured the pipeline script in the Jenkins job's Pipeline section. This allowed Jenkins to read and execute the pipeline definition.

<img width="940" height="474" alt="image" src="https://github.com/user-attachments/assets/0727a0d7-794e-4558-93d7-e7f072c86d6e" />


### Step 21 - Viewing the Jenkins Pipeline Build Console Output

We opened the build console output to review the messages generated while Jenkins executed the pipeline.

<img width="940" height="474" alt="image" src="https://github.com/user-attachments/assets/e0a0aa16-40df-4354-b05d-fc825cbee5b8" />


### Step 22 - Reviewing the Jenkins Pipeline Stage View

We reviewed the Stage View to understand the progress and status of individual stages in the pipeline.

<img width="940" height="471" alt="image" src="https://github.com/user-attachments/assets/4c18c743-8bf0-4e2a-b38d-478a361758d1" />


## 4. Key Learnings

- Learned how to launch and configure an Ubuntu EC2 instance for hosting Jenkins.
- Practised connecting to a remote Linux server using SSH and a private key.
- Understood why Java is required to run Jenkins.
- Learned how to check the Jenkins service status.
- Learned how to create a Jenkins Pipeline item.
- Understood how a Jenkinsfile defines stages and steps.
- Learned how to review console logs, pipeline stages and build results.

## 5. Conclusion

Successfully prepared an Ubuntu EC2 instance for Jenkins, connected to it through SSH, installed the required Java runtime and verified the Jenkins service. The initial Jenkins setup was completed, and the Jenkins dashboard and Plugin Manager were explored. A basic Jenkins Pipeline item was created, and a Jenkinsfile containing Git Checkout, Build, Test and Deploy stages was written and configured.

Overall, this practical provided an understanding of Jenkins installation, configuration and basic pipeline automation used in DevOps.
