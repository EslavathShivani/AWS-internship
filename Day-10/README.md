
# INTERNSHIP DAILY REPORT

# DAY 10 - Docker Fundamentals & Docker Run

**(STU-00045)**

## 1. Introduction

Docker is a platform used to build, distribute, and run applications in containers. It helps package an application along with its required libraries, dependencies, and configuration files so that it can run consistently across different environments.

## 2. Objectives

- To understand Docker images and containers.
- To learn Docker commands and container management.
- To run applications using Docker.
- To understand port mapping.
- To deploy a Course Registration Portal on AWS EC2.
- To access the application through a public IP/DNS.

## 3. Concepts Learned

### 1. Container

A container is an isolated environment in which an application and its required files, libraries, and dependencies can run.

Containers share the host operating system's kernel while keeping application processes and environments isolated.

**Advantages of Containers:**
- Isolation
- Portability
- Lightweight execution
- Faster startup
- Consistent application environment

### 2. Docker

Docker is a platform and set of tools used to build, distribute, and run applications in containers.

**Docker Uses:**
- Consistency
- Isolation
- Portability
- Efficiency
- Repeatability
- Deployment

**Docker Tools:**

- **Docker CLI:** Command-line interface used to execute Docker commands.
- **Docker Engine:** Core technology used to build and run containers.
- **Docker Desktop:** Application used to manage Docker on supported operating systems.
- **Docker Hub:** Registry used to store, find, and share Docker images.
- **Docker Compose:** Tool used to define and run multi-container applications.
- **Dockerfile:** Text file containing instructions to build a Docker image.

### 3. Docker Engine

Docker Engine is the core client-server technology used to build and run containers.

**Main Components:**

- Docker Client
- Docker Daemon (dockerd)
- Docker REST API

The Docker daemon manages images, containers, networks, and volumes. It works with lower-level components such as containerd and runc to execute containers.

### 4. Docker Architecture

Docker follows a client-server architecture.

**Main Components:**

- Docker CLI
- Docker API
- Docker Daemon
- Containerd
- Runc
- Docker Hub / Image Registry

**Working of Docker Architecture:**

1. The user enters a Docker command through the Docker CLI.
2. The CLI sends the request to the Docker daemon through the Docker API.
3. The daemon checks whether the required image is available locally.
4. If the image is unavailable, Docker downloads it from a registry.
5. Docker creates and starts a container using the image.
6. The application runs inside the container.

### 5. Docker Image

A Docker image is a read-only template used to create containers. It contains application files, libraries, and configuration required to run an application.

**Examples:**

- Nginx – Web server.
- Ubuntu – Linux operating system filesystem.
- Redis – In-memory data store.
- MySQL – Database server.

**Command:**

```bash
docker pull nginx
```

**Explanation:** Downloads the Nginx image from the default Docker registry.

### 6. Docker Container

A Docker container is a runnable instance of a Docker image. It provides an isolated environment to execute an application.

Multiple containers can be created from the same Docker image.

**Difference between Docker Image and Container**

| Docker Image | Docker Container |
|---|---|
| Read-only template. | Instance created from an image. |
| Used to create containers. | Used to run applications. |
| Stored locally or in a registry. | Managed by Docker Engine. |
| Multiple containers can use one image. | Each container has its own lifecycle. |

### 7. Docker vs Virtual Machine

Both Docker containers and virtual machines provide isolation, but their architectures are different.

**Docker Containers:**

- Share the host operating system kernel.
- Lightweight compared to virtual machines.
- Start quickly.
- Package applications and dependencies.

**Virtual Machines:**

- Run their own guest operating system.
- Require more system resources.
- Usually take longer to start.
- Provide a complete operating system environment.

| Docker Containers | Virtual Machines |
|---|---|
| Share host OS kernel. | Run separate guest OS kernels. |
| Lightweight. | Comparatively heavyweight. |
| Faster startup. | Slower startup. |
| Package application and dependencies. | Include a complete guest OS. |
| Suitable for portable deployment. | Suitable when a separate OS is required. |

### 8. Docker Run

The docker run command is used to create a new container from an image and start it.

**Syntax:**

```bash
docker run [OPTIONS] IMAGE [COMMAND] [ARG...]
```

**Example:**

```bash
docker run hello-world
```

**Explanation:**

1. Docker checks whether the image is available locally.
2. If the image is missing, Docker downloads it.
3. Docker creates a container from the image.
4. The container executes its configured command.
5. The output is displayed in the terminal.

### 9. Important Docker Commands

| Command | Description |
|---|---|
| `docker --version` | Displays Docker CLI version. |
| `docker version` | Displays client and server version information. |
| `docker info` | Displays Docker system information. |
| `docker pull nginx` | Downloads the Nginx image. |
| `docker images` | Lists available images. |
| `docker run hello-world` | Runs a sample container. |
| `docker ps` | Lists running containers. |
| `docker ps -a` | Lists all containers. |
| `docker logs my-nginx` | Displays container logs. |
| `docker stop my-nginx` | Stops a running container. |
| `docker start my-nginx` | Starts a stopped container. |
| `docker restart my-nginx` | Restarts a container. |
| `docker rm my-nginx` | Removes a stopped container. |
| `docker rmi nginx` | Removes a local image. |

### 10. Port Mapping

Port mapping is the process of connecting a port on the host machine to a port inside a Docker container.

It allows users to access applications running inside containers through a browser or other network client.

**Syntax:**

```bash
docker run -d -p HOST_PORT:CONTAINER_PORT IMAGE
```

**Example:**

```bash
docker run -d --name web-app -p 8080:80 nginx
```

**Explanation:**

- `-d` – Runs the container in detached mode.
- `--name web-app` – Assigns a name to the container.
- `-p` – Maps the host port to the container port.
- `8080` – Host machine port.
- `80` – Container port.
- `nginx` – Docker image.

The application can be accessed using:

```text
http://localhost:8080
```

### 11. Docker Container Lifecycle

The Docker container lifecycle describes the different states of a container from creation to removal.

**Important Lifecycle Commands:**

| Command | Purpose |
|---|---|
| `docker create` | Creates a container without starting it. |
| `docker run` | Creates and starts a container. |
| `docker start` | Starts an existing stopped container. |
| `docker stop` | Stops a running container. |
| `docker restart` | Restarts a container. |
| `docker pause` | Suspends container processes. |
| `docker unpause` | Resumes container processes. |
| `docker kill` | Immediately sends a kill signal. |
| `docker rm` | Removes a stopped container. |

A container enters the exited state when its main process finishes. It remains available in the container list until it is removed.

## 4. Practical Implementation

### Step 1 - Launch an EC2 Instance and Connect

- Opened the AWS Management Console.
- Navigated to the EC2 service.
- Selected the running EC2 instance.
- Connected to the Ubuntu instance using SSH through Git Bash.
- Verified the connection and accessed the application directory.



<img width="1901" height="905" alt="day10-1" src="https://github.com/user-attachments/assets/d0003bbf-af90-4a19-87d1-4c9292a304ba" />


<img width="1910" height="912" alt="day10-2" src="https://github.com/user-attachments/assets/d418b9b3-2b6d-4834-a45f-93b7afb7065c" />


<img width="895" height="841" alt="day10-3" src="https://github.com/user-attachments/assets/682e2b74-269a-4cd0-ab39-6f585f581c42" />

### Step 2 - Installing Docker

The Dockerfile was checked and Docker was installed on the EC2 Ubuntu instance.

**Command:**

```bash
cat Dockerfile
```

**Command used for Docker installation:**

```bash
sudo apt install docker.io
```

<img width="940" height="723" alt="image" src="https://github.com/user-attachments/assets/6754e05f-70eb-40f3-8b81-81098b3ef12e" />


### Step 3 - Checking the Dockerfile

The Docker installation was verified by running the sample Hello World container.

**Command:**

```bash
docker run hello-world
```

If permission is denied while accessing the Docker daemon, the command can be executed with sudo.

**Command:**

```bash
sudo docker run hello-world
```

The Hello World image was downloaded and executed successfully, confirming that Docker was working.

<img width="940" height="607" alt="image" src="https://github.com/user-attachments/assets/a2149fb6-0ba8-4123-b756-b5079bdb036d" />

<img width="940" height="693" alt="image" src="https://github.com/user-attachments/assets/c71a1949-3863-4800-856f-88d19751d9a1" />

### Step 4 - Building a Docker Image

The Docker image was built using the Dockerfile available in the project directory.

**Command:**

```bash
docker build -t workshop-app:version1 .
```

- `docker build` – Builds a Docker image.
- `-t` – Assigns a name and tag to the image.
- `workshop-app` – Image name.
- `version1` – Image tag.
- `.` – Specifies the current directory as the build context.

The Docker image was built successfully using the project files.

<img width="940" height="1028" alt="image" src="https://github.com/user-attachments/assets/e1a45603-b42c-4268-99dc-b5744ba8d800" />

### Step 5 - Running the Docker Image

The available Docker images were listed to verify whether the newly built image was present.

**Command:**

```bash
docker images
```

The generated workshop-app image was verified in the image list.
<img width="940" height="538" alt="image" src="https://github.com/user-attachments/assets/3755abfa-eb53-4939-a7c0-06672ed1a1f0" />


### Step 6 - Stopping and Removing the Container and Image

The running container was stopped using its container ID. The Docker image was then removed, and the available containers and images were checked using Docker commands.

**Command 1 - Listing Running Containers:**

```bash
docker ps
```

**Command 2 - Stopping the Container:**

```bash
docker stop <container_id>
```

**Command 3 - Removing the Docker Image:**

```bash
docker rmi workshop-app:version1
```

**Command 4 - Listing All Containers:**

```bash
docker ps -a
```

**Command 5 - Listing Available Images:**

```bash
docker images
```

### Step 7 - Rebuilding the Docker Image

After removing the previous Docker image, the image was rebuilt using the same Dockerfile.

**Command 1 - Building the Image:**

```bash
docker build -t workshop-app:version1 .
```

**Command 2 - Checking Available Images:**

```bash
docker images
```

The newly built image was verified in the Docker image list.


<img width="1425" height="695" alt="day10-9" src="https://github.com/user-attachments/assets/40cf285a-233a-48b9-be91-90ed4728871e" />



<img width="940" height="601" alt="image" src="https://github.com/user-attachments/assets/81f0f20e-8704-4516-9b32-11a6b541c5fc" />


### Step 8 - Running the Container with Port Mapping

The Docker container was started with port mapping to make the application accessible through a web browser.

**Command:**

```bash
docker run --name workshop -p <host_port>:<container_port> -d workshop-app:version1
```

**Explanation:**

- `--name workshop` – Assigns the container name as workshop.
- `-p` – Maps the host port to the container port.
- `-d` – Runs the container in detached mode.
- `workshop-app:version1` – Specifies the Docker image.

The Course Registration Portal was accessed through the EC2 public IP address and the mapped application port.
<img width="940" height="499" alt="image" src="https://github.com/user-attachments/assets/a5d7eee5-2c87-4b66-8f48-1b69ca3703a0" />


### Step 9 - Stopping the Docker Container

The running Docker container was stopped using its assigned container name.

**Command:**

```bash
docker stop workshop
```

The container was stopped successfully.


<img width="940" height="136" alt="image" src="https://github.com/user-attachments/assets/b053a461-b33e-4c36-9cbc-6acdd32f1c8e" />


### Step 10 - Verifying Application Shutdown

- Opened the application URL again in the browser.
- Checked whether the Course Registration Portal was accessible.
- The browser displayed the "This site can't be reached" message.
- This confirmed that the application was no longer accessible after stopping the Docker container.


<img width="940" height="429" alt="image" src="https://github.com/user-attachments/assets/bb60d259-47f8-4628-b589-fced25ffa4f4" />


## 5. Learning Outcomes

- Understood Docker fundamentals and containerization.
- Learned the difference between Docker images and containers.
- Understood Docker Engine and its architecture.
- Practiced downloading and managing Docker images.
- Learned how to create, run, stop, restart, and remove containers.
- Understood port mapping and accessed an Nginx application through a browser.

## 6. Conclusion

In this session, I gained practical knowledge of Docker fundamentals and container management. I learned how Docker images are used to create containers and how Docker Engine manages their execution. I successfully downloaded the Nginx image, created and executed a container, accessed the Nginx welcome page using port mapping, and performed container management operations using Docker commands.

This practical session helped me understand how Docker simplifies application deployment by providing isolated, lightweight, and consistent execution environments.
