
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


<img width="940" height="448" alt="image" src="https://github.com/user-attachments/assets/3c2ccecb-9247-4ac3-8b50-f6d83a24d594" />


#### Step 2 - Connecting to the Instance

Connected to the EC2 instance using the PEM key through Git Bash. After establishing the connection, navigated to the workshop project directory.

<img width="940" height="449" alt="image" src="https://github.com/user-attachments/assets/47d60d96-b2c1-4d72-a5e1-04cf68227176" />

<img width="842" height="603" alt="image" src="https://github.com/user-attachments/assets/e6c78a9b-d4cd-450a-bf19-16cc10a96568" />

#### Step 3 - Searching for Maven on Docker Hub

Opened the Docker Hub website and searched for the Maven image. Explored the available Maven versions to select a suitable base image for the project.

<img width="940" height="449" alt="image" src="https://github.com/user-attachments/assets/20cfe4a9-fa09-465d-8963-1c336cd448ea" />


#### Step 4 - Selecting the Maven Base Image

Selected the Maven image with the tag `4.0.0-rc-7-eclipse-temurin-25-alpine`. This image provides Maven and Java 25 in an Alpine-based environment.

The image reference was copied for use in the Dockerfile.


<img width="940" height="546" alt="image" src="https://github.com/user-attachments/assets/3d866841-940a-44f9-839a-cca99719e79b" />

#### Step 5 - Preparing a New Dockerfile

Renamed the existing Dockerfile to Dockerfile-ORJF to preserve the original file. Then opened a new Dockerfile using the Nano text editor.

**Commands:**

```bash
mv Dockerfile Dockerfile-ORJF
```

```bash
nano Dockerfile
```

<img width="940" height="893" alt="image" src="https://github.com/user-attachments/assets/c058833c-e521-4fe4-9275-ec616c5cfb6a" />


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

<img width="940" height="328" alt="image" src="https://github.com/user-attachments/assets/3142377d-d150-4504-9c94-12d2ba1e3ab6" />


#### Step 7 - Verifying the Dockerfile

After saving the Dockerfile, displayed its contents using the cat Dockerfile command to verify that all instructions were added correctly.

**Command:**

```bash
cat Dockerfile
```


<img width="940" height="361" alt="image" src="https://github.com/user-attachments/assets/8f00b156-9971-4b43-a270-9ad9fac9a553" />

#### Step 8 - Building the Custom Docker Image

Used the Docker build command to create a new image for the workshop application with the version 2 tag.

**Command:**

```bash
docker build -t workshop:v2 .
```

<img width="940" height="640" alt="image" src="https://github.com/user-attachments/assets/a4ef5025-44b6-4184-af8b-666258262fbc" />


<img width="940" height="598" alt="image" src="https://github.com/user-attachments/assets/8fdd5850-800c-4d6a-a004-43c5bd10bf78" />

#### Step 9 - Running the Custom Image

After successfully building the image, executed it using the docker run command to start the workshop application inside a container.

**Command:**

```bash
docker run -d --name workshop-app-v2 -p 8081:8081 workshop:v2
```

<img width="940" height="137" alt="image" src="https://github.com/user-attachments/assets/cf72c78a-1642-43ee-a375-febb3ef9b579" />

#### Step 10 - Accessing the Registration Portal

Opened the application through the browser using the mapped port. The workshop registration portal was displayed successfully, confirming that the application was running inside the Docker container.

<img width="940" height="499" alt="image" src="https://github.com/user-attachments/assets/b2eeaba9-5912-4e94-a3fa-c8215cf52b7a" />


#### Step 11 - Accessing the Running Container

Used the docker exec command with the container ID to enter the running container and access its internal environment through the Bash shell.

**Command:**

```bash
docker exec -it <container_id> /bin/bash
```
<img width="940" height="264" alt="image" src="https://github.com/user-attachments/assets/98a140fe-84da-452f-bd9b-71900db8bb82" />



### 5. Key Learnings

- Understood the purpose and importance of Dockerfiles.
- Learned commonly used Dockerfile instructions.
- Explored Maven base images on Docker Hub.
- Practised creating and editing a Dockerfile using Nano.
- Learned to build applications using Maven inside Docker.
- Understood custom Docker image creation.

### 6. Conclusion

In this session, I learned how to create and use a Dockerfile to build a custom Docker image. I explored important Dockerfile instructions such as FROM, WORKDIR, COPY, RUN, CMD, ENTRYPOINT, LABEL, and EXPOSE. I also practised selecting a Maven base image, writing Dockerfile instructions, building a custom image, running the application, accessing the Course Registration Portal, and entering the running container using the docker exec command.
