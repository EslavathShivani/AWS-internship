
# INTERNSHIP DAILY REPORT

# Day 18 – Jenkins and CI/CD Automation

**(STU-00045)**

## 1. Objectives

- To understand Jenkins and its role in DevOps automation.
- To learn CI/CD concepts and Jenkins pipelines.
- To understand Jenkinsfile and GitHub webhook integration.
- To explore Jenkins plugins and controller-agent architecture.
- To learn how Jenkins automates application build, testing and deployment.

## 2. Concepts Learned

### 1. Introduction to Jenkins

Jenkins is an open-source automation tool widely used in software development and DevOps. It helps automate different activities involved in the software development lifecycle, such as building applications, testing code, analysing code quality and deploying applications.

Whenever developers introduce new features or modify existing functionality, the updated code needs to go through several processes before it is released. Performing these processes manually for every change can be time-consuming and may lead to human errors.

Jenkins simplifies this process by connecting different tools and automating their execution through pipelines. It can integrate with tools such as GitHub, Maven, SonarQube and Docker.

### 2. Why Do We Need Automation?

As software applications grow, the number of code changes, builds and tests also increases. Manually performing every task after each change becomes difficult to manage.

Automation allows these activities to be performed consistently whenever new code is introduced.

**Importance of Automation**

- Reduces repetitive manual work.
- Helps detect bugs at an early stage.
- Reduces the possibility of human errors.
- Improves software quality.
- Saves development and testing time.
- Makes application releases faster and more consistent.
- Allows developers to focus on developing new features.

**Automated Software Development Workflow:**

```text
Source Code
     |
     v
Application Build
     |
     v
SAST (SonarQube)
     |
     v
Docker Image Creation
     |
     v
Image Scanning
     |
     v
Deployment
```

In this workflow, Jenkins coordinates the different stages of software development.

- **Source Code:** Developers write or modify application code and store it in GitHub.
- **Build:** The source code is compiled and packaged into an executable application.
- **SAST:** Static Application Security Testing examines source code for potential security issues. Tools such as SonarQube also help analyse code quality and identify bugs.
- **Image Creation:** The application is packaged into a Docker image.
- **Image Scanning:** The container image is examined for known vulnerabilities.
- **Deployment:** The validated application is released into the required environment.

### 3. Continuous Integration (CI)

Continuous Integration (CI) is a software development practice in which developers frequently integrate their code changes into a shared repository.

Whenever a developer adds a new feature or modifies existing code, the updated code is committed and pushed to GitHub. Jenkins automatically detects the changes and triggers the configured pipeline.

**Working of Continuous Integration**

1. Developers write or modify application code.
2. Changes are committed and pushed to GitHub.
3. Jenkins receives a notification about the changes.
4. The CI pipeline is triggered automatically.
5. Jenkins retrieves the latest source code.
6. The application is built and tested.
7. Code quality and errors are analysed.
8. Developers receive the pipeline results.

**Main Objective:**

The main objective of CI is to identify bugs and integration problems as early as possible. It helps developers fix issues before the application moves to the release or deployment stage.

**Key Point:** CI focuses on automatically integrating, building and validating code. It does not necessarily deploy every change directly to production.

### 4. Continuous Delivery and Continuous Deployment (CD)

Continuous Delivery and Continuous Deployment extend the Continuous Integration (CI) process by automating the application release and deployment workflow.

#### 4.1 Continuous Delivery

Continuous Delivery ensures that the application is always maintained in a release-ready state through automated building, testing and validation.

The application can be deployed to production whenever required, but the final release generally requires manual approval.

**Key Activities:**

- Build and test the application automatically.
- Validate the application before release.
- Maintain a stable, release-ready version.
- Obtain manual approval before production deployment.

#### 4.2 Continuous Deployment

Continuous Deployment takes automation further by automatically releasing application changes into production after all required tests and validation checks are successful.

It generally involves three environments:

- **Testing Environment:** Verifies application functionality and identifies errors.
- **Staging Environment:** Tests the application in an environment similar to production.
- **Production Environment:** Hosts the live application for actual users.

If any required check fails, the deployment process stops until the issue is resolved.

**Difference Between CI, Continuous Delivery and Continuous Deployment**

| Feature | Continuous Integration | Continuous Delivery | Continuous Deployment |
|---|---|---|---|
| Main purpose | Integrate and validate code | Maintain release readiness | Automatically release changes |
| Build and testing | Automated | Automated | Automated |
| Production release | Not its main objective | Manual approval | Automatic |
| Main focus | Early bug detection | Release readiness | Automated deployment |

### 5. How Jenkins Works

Jenkins is an automation server that connects source code repositories with tools required for building, testing and deploying applications.

The main components involved in a Jenkins workflow are:

**1. GitHub:** Stores and manages application source code. Developers push their code changes to the repository.

**2. Application Code:** Contains the features and functionality developed by the team. Jenkins retrieves this code for automated processing.

**3. Jenkinsfile:** A file that defines the instructions and stages of a Jenkins pipeline. It is generally stored in the application's source code repository.

A Jenkinsfile can define the following stages:

- Source code checkout
- Application build
- Automated testing
- Code quality analysis
- Docker image creation
- Image scanning
- Application deployment

### 6. Jenkins Pipeline

A Jenkins Pipeline is a sequence of automated stages used to manage the software development and delivery process.

**Jenkins Pipeline Workflow:**

```text
GitHub Repository
       |
       v
Jenkins Pipeline Trigger
       |
       v
Source Code Checkout
       |
       v
Application Build
       |
       v
Automated Testing
       |
       v
Code Quality Analysis
       |
       v
Docker Image Creation
       |
       v
Image Scanning
       |
       v
Application Deployment
```

Each stage performs a specific task and passes the result to the next stage. If a required stage fails, Jenkins can stop the pipeline to prevent faulty application versions from proceeding to deployment.

**Importance of Jenkins Pipeline:**

- Automates repetitive development tasks.
- Reduces manual errors.
- Improves build and testing consistency.
- Helps identify issues early.
- Simplifies application delivery and deployment.

### 7. GitHub Webhooks and Jenkins

A webhook is a mechanism that allows one application to notify another application when a specific event occurs.

In Jenkins, GitHub webhooks automatically notify the Jenkins server whenever code changes are pushed to a repository. This notification triggers the configured Jenkins pipeline.

**Working of GitHub Webhooks**

1. Developer modifies the application code.
2. Changes are committed and pushed to GitHub.
3. GitHub detects the push event.
4. GitHub sends a webhook notification to Jenkins.
5. Jenkins triggers the configured pipeline.
6. Jenkins retrieves the updated code and starts the build and testing process.

**Webhook Communication Flow:**

```text
Developer
    |
    v
Commit and Push
    |
    v
GitHub Repository
    |
    v
Webhook Notification
    |
    v
Jenkins Server
    |
    v
Pipeline Execution
```

**Key Benefit:** Webhooks automate pipeline triggering and eliminate the need to manually start a Jenkins build after every code update.

### 8. Jenkins Architecture

Jenkins uses a Controller-Agent Architecture to manage and execute automation tasks across multiple machines.

#### 8.1 Jenkins Controller

The Jenkins controller is the central component responsible for managing the Jenkins environment.

**Responsibilities:**

- Manages jobs and pipeline configurations.
- Receives pipeline triggers.
- Schedules build requests.
- Assigns tasks to available agents.
- Monitors execution and maintains build results.

#### 8.2 Jenkins Agents

Jenkins agents are worker machines or processes that execute tasks assigned by the controller.

**Responsibilities:**

- Build applications.
- Execute automated tests.
- Perform code analysis.
- Create Docker images.
- Execute deployment tasks.

#### 8.3 Controller-Agent Architecture

<img width="1536" height="887" alt="Jenkins Architecture Workflow Infographic" src="https://github.com/user-attachments/assets/6e958fcd-cb4c-4bd6-9a5c-7ccf744921f5" />


The controller manages and distributes tasks, while agents execute them. Multiple agents help distribute workloads and improve pipeline execution efficiency.

**Difference Between Controller and Agent**

| Jenkins Controller | Jenkins Agent |
|---|---|
| Manages the Jenkins environment. | Executes assigned tasks. |
| Schedules build requests. | Performs build and testing activities. |
| Assigns tasks to agents. | Provides execution resources. |
| Monitors pipeline execution. | Returns execution results. |

### 9. Jenkins Plugins

Plugins are additional software components that extend Jenkins functionality and allow integration with different DevOps tools.

**Common Jenkins Plugins:**

| Plugin | Purpose |
|---|---|
| Git Plugin | Retrieves source code from Git repositories. |
| GitHub Plugin | Integrates Jenkins with GitHub. |
| Pipeline Plugin | Creates and executes Jenkins pipelines. |
| Maven Integration Plugin | Supports Maven-based application builds. |
| SonarQube Scanner Plugin | Integrates SonarQube for code quality analysis. |
| Docker Pipeline Plugin | Supports Docker operations within pipelines. |

Plugins make Jenkins flexible and help integrate different tools into the software development lifecycle.

### 10. Advantages of Jenkins

- Open-source and customizable automation tool.
- Supports Continuous Integration and Continuous Delivery.
- Automates building, testing and deployment.
- Helps identify errors and bugs early.
- Integrates with GitHub, Maven, SonarQube and Docker.
- Supports distributed execution using multiple agents.
- Provides plugins to extend functionality.

## 11. Conclusion

In this session, I learned how Jenkins automates software development activities through Continuous Integration and Continuous Delivery or Deployment. I understood how GitHub webhooks trigger Jenkins pipelines automatically and how the controller-agent architecture distributes tasks across multiple machines. I also learned about Jenkins plugins and their integration with tools such as GitHub, Maven, SonarQube and Docker.

This session helped me understand how Jenkins improves automation, reduces manual effort and supports a reliable software development and deployment process.
