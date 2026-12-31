
# INTERNSHIP DAILY REPORT

# Day 22 & Day 23 – Jenkins Master-Slave Architecture, Agent Configuration and Docker Integration

**(STU-00045)**

## 1. Objectives

To understand Jenkins Master-Slave architecture and learn how to configure and connect Jenkins agents. To explore Jenkins tools, credentials and Docker integration for executing automated pipeline tasks on slave nodes.

## 2. Concepts Learned

### 1. Jenkins Master-Slave Architecture

Learned how Jenkins works using Master-Slave architecture. The master node controls and manages the entire build process. Slave nodes perform the tasks assigned by the master. This architecture helps distribute workloads between multiple machines. It also improves the efficiency of CI/CD pipeline execution.

### 2. Jenkins Nodes and Agents

Learned about Jenkins nodes and agents and their importance in distributed builds. A node is a machine where Jenkins performs tasks. An agent is a program that runs on a node and executes the assigned jobs. Agents help distribute workloads instead of running every task on the master. This makes pipeline execution more flexible and efficient.

### 3. Built-in Node

Learned about the built-in node, which is available by default in Jenkins. It is the machine where the Jenkins controller runs. It can also execute build jobs and pipeline tasks. Understood that additional agent nodes can be created to share the workload. This helps manage build execution across different machines.

### 4. Slave Node Configuration

Learned how to create a new slave node in Jenkins using the Manage Jenkins section. Understood how to provide a node name and select the Permanent Agent option. Also learned about remote root directory, number of executors and labels. These settings help Jenkins identify and manage the agent. The configured agent can execute pipeline tasks assigned by the master.

### 5. SSH Connection

Learned how Jenkins connects to remote EC2 instances using SSH. Understood the role of SSH usernames and private keys in secure authentication. Practised connecting to an EC2 instance using Git Bash. Also learned how Jenkins uses SSH credentials to launch an agent. This connection allows the master to communicate with the slave node.

### 6. Jenkins Tools Configuration

Learned how to configure tools required for pipeline execution in Jenkins. Explored the Tools section under Manage Jenkins. Understood how to configure JDK and Maven installations. These tools are required to compile, test and build Java applications. Proper tool configuration helps Jenkins execute pipeline stages correctly.

### 7. Build Parameters

Learned about build parameters and their purpose in Jenkins pipelines. Parameters allow users to provide input values before starting a build. They can be used to select branches, environments or other build options. This makes pipeline execution more flexible. Parameters also help reuse the same pipeline for different requirements.

### 8. Environment Variables

Learned about environment variables and their use in Jenkins pipelines. They store values that can be accessed during pipeline execution. These variables help manage configuration details and application settings. They can also be used to pass information between pipeline steps. Environment variables make pipeline scripts easier to manage.

### 9. Jenkins Credentials

Learned how Jenkins stores sensitive information securely using the Credentials section. Explored different credential types, including username and password and SSH private key. Understood how credentials are used to connect with external services. Practised adding Docker Hub login details in Jenkins. These credentials help avoid writing passwords directly inside pipeline scripts.

### 10. Docker Integration

Learned how Docker is integrated with Jenkins for application deployment. Understood how Docker images are created using a Dockerfile. Explored Docker Hub repositories for storing application images. Also learned how Jenkins can log in to Docker Hub and push images using stored credentials. This integration helps automate application packaging and deployment.

### 11. Jenkins Plugins

Learned about Jenkins plugins and their importance in extending Jenkins functionality. Explored the Plugin Manager under Manage Jenkins. Understood how to search for required plugins in the Available Plugins section. Practised selecting and installing a plugin. Plugins provide additional support for tools and technologies used in CI/CD pipelines.

### 12. Pipeline Agent Configuration

Learned how to configure the agent section in a Jenkins pipeline script. Understood how labels are used to select a particular Jenkins agent. Practised assigning pipeline tasks to the slave node using its label. Also learned how to update and save pipeline configurations. This allows Jenkins to execute pipeline stages on the selected agent instead of the built-in node.

## 3. Practical Implementation

### Step 1 - Checking Available Elastic IP Addresses

Opened the AWS EC2 dashboard and selected Elastic IP Addresses. Checked the available Elastic IP addresses for the Jenkins master instance.

<img width="940" height="444" alt="image" src="https://github.com/user-attachments/assets/c2365aa3-5d86-439f-af9e-4db7bca79565" />


### Step 2 - Selecting an Elastic IP Address

Selected an Elastic IP address and reviewed its network settings before associating it with the EC2 instance.


<img width="940" height="445" alt="image" src="https://github.com/user-attachments/assets/40fd1d84-45da-44ae-bde7-01e773d2bdcf" />

### Step 3 - Allocating the Elastic IP Address

Allocated the Elastic IP address and checked the success message displayed by AWS.


<img width="940" height="446" alt="image" src="https://github.com/user-attachments/assets/d3d49b1f-620c-4978-b811-669185a4817d" />

### Step 4 - Associating the Elastic IP with EC2

Selected the EC2 instance and its network interface to associate the Elastic IP address with the Jenkins master.

<img width="940" height="445" alt="image" src="https://github.com/user-attachments/assets/fc2b729d-f1a1-4dc8-8f46-85a86ccdb5a0" />


### Step 5 - Verifying Elastic IP Association

Checked the Elastic IP page and confirmed that the selected public IP address was associated with the EC2 instance.

<img width="940" height="444" alt="image" src="https://github.com/user-attachments/assets/39fa1b48-8f28-4240-a5db-58f962443a40" />


### Step 6 - Checking EC2 Instances

Opened the EC2 Instances page and checked the Jenkins master instance and its public IP address.

<img width="940" height="454" alt="image" src="https://github.com/user-attachments/assets/3e439a07-dbf8-4d92-923b-1b7962ca9feb" />


### Step 7 - Adding the Docker Push Stage

Opened the Jenkinsfile in VS Code and added a Docker Push stage. This stage uses Jenkins credentials to log in to Docker Hub and push the application image to the repository.

<img width="940" height="653" alt="image" src="https://github.com/user-attachments/assets/0394da66-23cf-40de-bb3e-f98225aa40f8" />


### Step 8 - Checking Jenkins and Docker Status

Opened Git Bash and connected to the Jenkins master. Checked the Jenkins service, available Docker images and running containers.

**Commands:**

```bash
sudo systemctl status jenkins
```

```bash
sudo docker images
```

```bash
sudo docker ps
```

<img width="940" height="493" alt="image" src="https://github.com/user-attachments/assets/490c69ec-552e-4fd6-9b3d-6f9c0169d2a8" />


### Step 9 - Saving the Updated Jenkinsfile

Opened the Jenkins pipeline configuration and checked the Docker Push stage. Saved the updated pipeline script.

<img width="940" height="465" alt="image" src="https://github.com/user-attachments/assets/3dc21986-75e3-4441-8329-a72c5de6aeff" />


### Step 10 - Checking Pipeline Execution

Opened the Jenkins Stage View and checked the execution status of the Git Checkout, Test, Build, Docker Image and Docker Deploy stages.

<img width="940" height="574" alt="image" src="https://github.com/user-attachments/assets/e45aa762-7251-4e6d-88f7-a10ecb1c74ba" />


### Step 11 - Opening Jenkins Credentials

Opened Manage Jenkins and selected Credentials. This section is used to store usernames and passwords securely.

<img width="940" height="475" alt="image" src="https://github.com/user-attachments/assets/fa2781bc-8ce2-4b84-b9c8-246715c6ce05" />


### Step 12 - Adding New Credentials

Opened the Credentials page and selected Add Credentials to create credentials for Docker Hub.

<img width="940" height="472" alt="image" src="https://github.com/user-attachments/assets/9e68ae12-423b-4c5b-8899-26437aafaead" />


### Step 13 - Selecting Credential Type

Selected Username with password as the credential type. This allows Jenkins to store the Docker Hub login details.

<img width="940" height="478" alt="image" src="https://github.com/user-attachments/assets/a6dadb76-bb89-4331-a94e-bc6f8b5ea9f2" />

### Step 14 - Entering Docker Hub Details

Entered the Docker Hub username and password. Added a credential ID and description, then clicked Create.

<img width="940" height="471" alt="image" src="https://github.com/user-attachments/assets/24e9c01e-71d7-4925-8b01-bf7473654e16" />


### Step 15 - Checking Saved Credentials

Returned to the Credentials page and checked whether the Docker Hub credentials were saved successfully.

<img width="940" height="472" alt="image" src="https://github.com/user-attachments/assets/2f21353e-08e2-4553-9799-3fae3d050797" />


### Step 16 - Checking Docker Push Stage

Opened Jenkins Stage View and checked the pipeline after adding Docker Hub credentials. Observed the status of the Docker Push stage.

<img width="940" height="465" alt="image" src="https://github.com/user-attachments/assets/512d30ce-2206-4605-bcc2-0551f413e6a2" />


### Step 17 - Launching a New EC2 Instance

Opened the AWS EC2 Launch Instance page to create a new instance for the Jenkins agent. Entered the instance name and selected the required operating system.

<img width="940" height="448" alt="image" src="https://github.com/user-attachments/assets/5fe35388-0bab-4f26-b0a3-8aa32beaedd7" />

### Step 18 - Selecting Instance Type and Key Pair

Selected the required EC2 instance type and configured the key pair. The key pair is used to connect securely to the instance.

<img width="940" height="301" alt="image" src="https://github.com/user-attachments/assets/9ba6362b-36d2-43ac-b254-e4fd78fa9205" />


### Step 19 - Configuring Network Settings, Storage and Launching the Instance

Configured the network settings and selected the required security group for the new EC2 instance. Checked the storage settings and reviewed the instance configuration. Clicked Launch Instance to create the new EC2 instance.

<img width="940" height="448" alt="image" src="https://github.com/user-attachments/assets/7d564096-6582-48a9-ae9a-dc5c0fee95dc" />


### Step 20 - Checking the New EC2 Instance

Opened the EC2 Instances page and checked the newly created instance and its status.

<img width="940" height="203" alt="image" src="https://github.com/user-attachments/assets/ef0d28f5-d90b-4a49-8015-d89bee48ddfe" />

### Step 21 - Connecting to the EC2 Agent Using SSH

Opened Git Bash and changed the hostname of the new EC2 instance to slave1. Reconnected to the instance using SSH and checked the connection.

**Commands:**

```bash
sudo hostnamectl set-hostname slave1
```

```bash
exit
```

```bash
ssh -i <key-file.pem> ubuntu@<public-ip>
```
<img width="940" height="639" alt="image" src="https://github.com/user-attachments/assets/83282734-7b47-489a-a3bd-aa6a8a930369" />


### Step 22 - Opening Jenkins Nodes

Opened Manage Jenkins and selected Nodes. Clicked New Node to add the newly created EC2 instance as a Jenkins agent.
<img width="940" height="471" alt="image" src="https://github.com/user-attachments/assets/ca4c6fa4-3fb2-4cfc-a151-415fd2ada39f" />


### Step 23 - Creating a Jenkins Agent

Entered the node name as jenkins_slave1 and selected Permanent Agent. This creates a separate machine to perform Jenkins build tasks.

<img width="940" height="475" alt="image" src="https://github.com/user-attachments/assets/d2759151-3acb-42a5-84fb-39084fc8d69f" />


### Step 24 - Selecting SSH Credentials

Selected SSH Username with private key as the credential type. This method is used to connect Jenkins with the agent securely.

<img width="940" height="474" alt="image" src="https://github.com/user-attachments/assets/7312fec3-6828-472d-90e8-5b24e94005c0" />


### Step 25 - Adding the Agent Private Key

Entered the SSH username and added the private key. Created the credential for connecting the Jenkins controller to the agent.

<img width="940" height="476" alt="image" src="https://github.com/user-attachments/assets/ecd2442f-8e1f-4ab3-bdac-a57f997c22e4" />


### Step 26 - Configuring Jenkins Agent Details

Entered the agent details, including the remote root directory, number of executors and labels. Selected the required launch method and availability settings.

<img width="940" height="478" alt="image" src="https://github.com/user-attachments/assets/af81f1f1-5149-40d0-8d3f-21f925268869" />


### Step 27 - Checking Jenkins Nodes

Opened the Nodes page and checked the available Jenkins nodes. Verified that jenkins_slave1 was added to the list.


<img width="940" height="473" alt="image" src="https://github.com/user-attachments/assets/2100dc1b-d2fa-411d-96fa-bda9954843ee" />


### Step 28 - Opening the Jenkins Agent

Opened the jenkins_slave1 agent page and checked its details. Selected Launch agent to start the connection process.


<img width="940" height="472" alt="image" src="https://github.com/user-attachments/assets/bc33c9de-2f06-40b5-9b54-d8e4c3cbf92e" />


### Step 29 - Checking Agent Connection

Tried to connect the Jenkins agent using the launch option. Checked the displayed message and connection details.


<img width="940" height="474" alt="image" src="https://github.com/user-attachments/assets/f16c8105-529a-4662-9b46-9a679936ef36" />


### Step 30 - Observing Agent Status

Checked the Jenkins agent page and observed the connection warning. The agent was not yet connected successfully.


<img width="940" height="472" alt="image" src="https://github.com/user-attachments/assets/20480e88-a85a-4ea7-bdc6-8b84604e5231" />

### Step 31 - Checking Java and Maven Installation

Opened Git Bash and connected to the slave node. Checked whether Java and Maven were installed. The terminal showed that these commands were not available.

**Commands:**

```bash
mvn -v
```

```bash
java -v
```

```bash
sudo apt update
```


<img width="940" height="522" alt="image" src="https://github.com/user-attachments/assets/baf2db49-d8b1-405c-ae32-9e3f0f354d3c" />


### Step 32 - Installing Docker on the Agent

Started installing Docker on the slave node. Docker is required to run container-related tasks on the agent.

**Command:**

```bash
sudo apt install docker.io -y
```


<img width="940" height="316" alt="image" src="https://github.com/user-attachments/assets/bdb6ac9a-bf8d-4a3a-b1e6-1a0fb7b31cf7" />


### Step 33 - Adding the User to the Docker Group

Added the Ubuntu user to the Docker group and checked the group membership. This allows the user to access Docker with the required permissions.

**Commands:**

```bash
sudo usermod -aG docker ubuntu
```

```bash
groups ubuntu
```

```bash
sudo docker ps
```


<img width="865" height="330" alt="image" src="https://github.com/user-attachments/assets/dd276cc5-9850-40a4-b525-0e11aeec0f7f" />


### Step 34 - Opening Jenkins Tool Configuration

Opened Manage Jenkins and selected Tools. This section is used to configure tools required for pipeline execution.


<img width="940" height="471" alt="image" src="https://github.com/user-attachments/assets/94609b06-ea6a-41fb-8d47-e9265dc48923" />


### Step 35 - Configuring JDK in Jenkins Tools

Opened the JDK installations section and added a JDK configuration. Entered the required name and installation details.


<img width="940" height="473" alt="image" src="https://github.com/user-attachments/assets/dbcdccbf-7945-492a-8309-fadca1556aaf" />


### Step 36 - Opening Jenkins Plugin Manager

Returned to Manage Jenkins and selected Plugins. This section is used to install additional Jenkins plugins.


<img width="940" height="479" alt="image" src="https://github.com/user-attachments/assets/7c21b684-89e2-4ff5-ab29-d68753fc060a" />

### Step 37 - Searching for the Required Plugin

Opened Available Plugins and searched for the required plugin. Selected the plugin and started the installation process.


<img width="940" height="531" alt="image" src="https://github.com/user-attachments/assets/165f2df6-39c2-4c35-a32e-3d9b5c2a5d3f" />


### Step 38 - Checking Plugin Installation

Opened Download Progress and checked the plugin installation status. Observed the progress and installation messages.


<img width="940" height="472" alt="image" src="https://github.com/user-attachments/assets/c47aad7f-d864-4195-9d81-3809df5208a4" />


### Step 39 - Configuring JDK Installation

Opened Jenkins Tools and added the JDK installation details. Entered the JDK name and Java installation path, then saved the configuration.


<img width="940" height="477" alt="image" src="https://github.com/user-attachments/assets/9185f25a-3eb3-4bf9-829d-f0cb2526e282" />

### Step 40 - Updating the Jenkins Pipeline Agent

Opened the Jenkins pipeline configuration and updated the agent section in the pipeline script. Saved the changes to apply the new agent configuration.


<img width="940" height="473" alt="image" src="https://github.com/user-attachments/assets/25ac7b7c-03f3-47d2-a8d7-0ae56325e751" />


### Step 41 - Updating Packages and Installing Java

Connected to the Jenkins slave node using Git Bash. Updated the Ubuntu package list using sudo apt update and started installing OpenJDK 21. Java is required to run the Jenkins agent process on the slave machine.


<img width="940" height="180" alt="image" src="https://github.com/user-attachments/assets/b69f99ee-fca3-45fb-902d-873d22d1db8c" />


### Step 42 - Verifying Java and Docker Services

Verified the Java installation using java --version. Also checked the Docker service using sudo systemctl status docker. Confirmed that Java 21 was installed and Docker was active and running.

**Commands:**

```bash
java --version
```

```bash
sudo systemctl status docker
```


<img width="940" height="494" alt="image" src="https://github.com/user-attachments/assets/1d039c67-27e3-49af-8011-58471d91ed9c" />


### Step 43 - Opening Jenkins Node Configuration

Opened Manage Jenkins and selected the Nodes section. This section is used to manage Jenkins built-in nodes and additional agent nodes.


<img width="940" height="474" alt="image" src="https://github.com/user-attachments/assets/5768bf68-a5fb-4503-989d-1e42a8bad18c" />


### Step 44 - Checking Jenkins Agent Logs

Opened the Log section of jenkins_slave1 to monitor the SSH connection and agent startup process. Checked the connection details and authentication messages.


<img width="940" height="493" alt="image" src="https://github.com/user-attachments/assets/92d69990-4955-42b5-85b5-b1d8594a2da1" />


### Step 45 - Verifying Successful Agent Connection

Checked the Jenkins agent log and verified the message "Agent successfully connected and online". This confirmed that the Jenkins master successfully established communication with the slave node.


<img width="940" height="483" alt="image" src="https://github.com/user-attachments/assets/388239c3-51c8-4884-8f26-bcacba2ac286" />


### Step 46 - Verifying Successful Jenkins Pipeline Execution

Opened the Jenkins Stage View and checked Build #16. All seven pipeline stages, including Tool Install, Git Checkout, Test, Build, Docker Image, Docker Deploy and Docker Push, completed successfully.


<img width="940" height="407" alt="image" src="https://github.com/user-attachments/assets/b0b97138-e81b-459f-9dd9-30b02bb9a297" />

## 4. Key Learnings

- Learned how to install and configure Jenkins on an AWS EC2 instance.
- Understood Jenkins pipeline creation and configuration.
- Learned to integrate GitHub with Jenkins for source code checkout.
- Practised automating Maven testing and application builds.
- Understood Docker image creation and container deployment.
- Learned to configure Docker Hub credentials and push images to a repository.
- Understood how to connect Jenkins agents using SSH credentials.
- Learned to monitor pipeline execution and troubleshoot build failures.

## 5. Conclusion

Successfully explored Jenkins-based CI/CD automation by integrating GitHub, Maven, Docker and Docker Hub. Learned how to configure Jenkins agents, execute pipeline stages and identify errors during automated application deployment.
