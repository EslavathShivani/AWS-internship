
# INTERNSHIP DAILY REPORT

## Day 11 – Dockerfile

### 1. Objectives

- To understand the purpose and structure of a Dockerfile.
- To learn commonly used Dockerfile instructions.
- To explore Maven base images on Docker Hub.
- To create a custom Dockerfile for a Spring Boot application.
- To build an application using Maven inside a Docker image.
- To configure and run a containerized application.

### 2. Concepts Learned

- **Introduction to Dockerfile:** A Dockerfile is a text file that contains a set of instructions used to build a Docker image. It defines the base image, working directory, application files, dependencies, and commands required to run an application.

- **Dockerfile Instructions:**

  - **FROM:** Specifies the base image from which the new Docker image is created.
  - **WORKDIR:** Sets the working directory inside the container.
  - **COPY:** Copies files and directories from the host system into the Docker image.
  - **RUN:** Executes commands during the image-building process.
  - **CMD:** Specifies the default command to execute when a container starts.
  - **ENTRYPOINT:** Defines the main executable that runs when the container starts.
  - **LABEL:** Adds metadata to a Docker image.
  - **EXPOSE:** Documents the port on which the application listens inside the container.

### 3. Docker Build Command

The docker build command is used to create a custom Docker image using the instructions provided in a Dockerfile.

**Syntax:**

```bash
docker build -t image_name:tag .
```

- `-t` assigns a name and tag to the image.
- `.` specifies the current directory as the build context.

### 4. Practical Implementation

#### Step 1 - Connecting to the EC2 Instance

Opened the AWS EC2 instance connection details and copied the required PEM key for connecting to the instance.


[Step 1 - Connecting to EC2](images/day11-step1.png)

#### Step 2 - Connecting to the Instance

Connected to the EC2 instance using the PEM key through Git Bash. After establishing the connection, navigated to the workshop project directory.

![Step 2 - Connecting to Instance](images/day11-step2.png)

#### Step 3 - Searching for Maven on Docker Hub

Opened the Docker Hub website and searched for the Maven image. Explored the available Maven versions to select a suitable base image for the project.

![Step 3 - Searching Maven](images/day11-step3.png)

#### Step 4 - Selecting the Maven Base Image

Selected the Maven image with the tag `4.0.0-rc-7-eclipse-temurin-25-alpine`. This image provides Maven and Java 25 in an Alpine-based environment.

The image reference was copied for use in the Dockerfile.

![Step 4 - Maven Base Image](images/day11-step4.png)

#### Step 5 - Preparing a New Dockerfile

Renamed the existing Dockerfile to Dockerfile-ORJF to preserve the original file. Then opened a new Dockerfile using the Nano text editor.

**Commands:**

```bash
mv Dockerfile Dockerfile-ORJF
```

```bash
nano Dockerfile
```

![Step 5 - Preparing Dockerfile](images/day11-step5.png)

#### Step 6 - Writing Dockerfile Instructions

Added the required instructions in the Nano editor to define the application environment and build process.

**Dockerfile:**

```dockerfile
FROM maven:4.0.0-rc-7-eclipse-temurin-25-alpine

LABEL maintainer="Viharika"

WORKDIR /App

COPY . .

RUN mvn clean package

RUN cp target/workshop-app.jar /App

EXPOSE 8081

ENTRYPOINT ["java", "-jar", "workshop-app.jar"]
```

**Explanation of the Dockerfile:**

- FROM selects the Maven and Java base image.
- LABEL specifies the maintainer information.
- WORKDIR creates and sets /App as the working directory.
- COPY copies the project files into the image.
- RUN mvn clean package builds the application and generates the JAR file.
- RUN cp target/workshop-app.jar /App copies the generated JAR file into the application directory.
- EXPOSE 8081 documents the application port.
- ENTRYPOINT starts the Spring Boot application using the generated JAR file.

![Step 6 - Dockerfile Instructions](images/day11-step6.png)

#### Step 7 - Verifying the Dockerfile

After saving the Dockerfile, displayed its contents using the cat Dockerfile command to verify that all instructions were added correctly.

**Command:**

```bash
cat Dockerfile
```

![Step 7 - Verifying Dockerfile](images/day11-step7.png)

#### Step 8 - Building the Custom Docker Image

Used the Docker build command to create a new image for the workshop application with the version 2 tag.

**Command:**

```bash
docker build -t workshop:v2 .
```

![Step 8 - Building Docker Image](images/day11-step8.png)

#### Step 9 - Running the Custom Image

After successfully building the image, executed it using the docker run command to start the workshop application inside a container.

**Command:**

```bash
docker run -d --name workshop-app-v2 -p 8081:8081 workshop:v2
```

![Step 9 - Running Custom Image](images/day11-step9.png)

#### Step 10 - Accessing the Registration Portal

Opened the application through the browser using the mapped port. The workshop registration portal was displayed successfully, confirming that the application was running inside the Docker container.

![Step 10 - Registration Portal](images/day11-step10.png)

#### Step 11 - Accessing the Running Container

Used the docker exec command with the container ID to enter the running container and access its internal environment through the Bash shell.

**Command:**

```bash
docker exec -it <container_id> /bin/bash
```

![Step 11 - Accessing Running Container](images/day11-step11.png)

### 5. Key Learnings

- Understood the purpose and importance of Dockerfiles.
- Learned commonly used Dockerfile instructions.
- Explored Maven base images on Docker Hub.
- Practised creating and editing a Dockerfile using Nano.
- Learned to build applications using Maven inside Docker.
- Understood custom Docker image creation.

### 6. Conclusion

In this session, I learned how to create and use a Dockerfile to build a custom Docker image. I explored important Dockerfile instructions such as FROM, WORKDIR, COPY, RUN, CMD, ENTRYPOINT, LABEL, and EXPOSE. I also practised selecting a Maven base image, writing Dockerfile instructions, building a custom image, running the application, accessing the Course Registration Portal, and entering the running container using the docker exec command.
