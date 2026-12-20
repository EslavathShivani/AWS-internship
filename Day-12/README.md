
# INTERNSHIP DAILY REPORT

# Day 12 – Docker Image Management & Push

**(STU-00045)**

## 1. Objectives

- To understand Docker image management and version tagging.
- To learn how to view and manage locally stored Docker images.
- To understand how to create and manage repositories in Docker Hub.
- To learn how to tag Docker images with repository names and version numbers.
- To push Docker images to Docker Hub and pull images when required.
- To understand how to safely remove Docker containers and images.

## 2. Concepts Covered

### 1. Docker Image Management

Understanding how to list, view, and manage Docker images stored locally using Docker commands.

### 2. Docker Images and Tags

Understanding Docker image names, repository names, and tags such as v1, v2, and latest to identify different image versions.

### 3. Docker Hub

Introduction to Docker Hub, a cloud-based container registry used to store, share, and distribute Docker images.

### 4. Docker Hub Repository

Creating and managing repositories in Docker Hub to store Docker images.

### 5. Docker Login and Authentication

Learning how to authenticate with Docker Hub using the docker login command and Personal Access Tokens (PAT).

### 6. Docker Image Tagging

Using the docker tag command to assign a repository name and version tag to an existing Docker image.

### 7. Docker Image Push

Using the docker push command to upload Docker images from a local system to Docker Hub.

### 8. Docker Image Pull

Using the docker pull command to download Docker images from Docker Hub to a local system or EC2 instance.

### 9. Docker Container and Image Removal

Understanding how to stop and remove containers and safely delete unused Docker images.

### 10. SSH Connection to EC2

Connecting to an Ubuntu EC2 instance using SSH to perform Docker image management operations on the remote server.

### 11. Practical Workflow Summary

**1. Check local images**

```bash
docker images
```

**2. Sign in (enter PAT when prompted)**

```bash
docker login -u YOUR_DOCKERHUB_USERNAME
```

**3. Tag the local image**

```bash
docker tag workshop-app:v2 YOUR_DOCKERHUB_USERNAME/workshop-app:v2
```

**4. Confirm the tag**

```bash
docker images
```

**5. Push to Docker Hub**

```bash
docker push YOUR_DOCKERHUB_USERNAME/workshop-app:v2
```

**6. Pull to verify/download**

```bash
docker pull YOUR_DOCKERHUB_USERNAME/workshop-app:v2
```

**7. List containers before cleanup**

```bash
docker ps -a
```

## 3. Practical Implementation

### Step 1 - Connect to the Linux EC2 Instance

Opened the AWS EC2 instance connection details and copied the required PEM key for connecting to the instance.

<img width="940" height="448" alt="image" src="https://github.com/user-attachments/assets/5ce8f5e7-f62b-447f-99ed-210b26af584b" />

### Step 2 – Connecting to the Instance

Connected to the EC2 instance using the PEM key through Git Bash. After establishing the connection, navigated to the workshop project directory.

<img width="940" height="499" alt="image" src="https://github.com/user-attachments/assets/6176db75-663c-4169-a0b2-f393ce6448fb" />
<img width="940" height="530" alt="image" src="https://github.com/user-attachments/assets/cac02a8d-c91f-4535-b2ac-65ab62e05139" />


### Step 3 - Check the Local Docker Images

**Command:**

```bash
docker images
```

This displays the repository, tag, image ID, creation time, and size. The local image list includes images such as workshop-app:v1 and workshop-app:v2.

<img width="940" height="173" alt="image" src="https://github.com/user-attachments/assets/a4e2d720-cf5a-4f3e-b29b-1500eb495d5e" />


### Step 4 - Understand Image Names and Tags

**Command:**

```bash
REGISTRY_USERNAME/REPOSITORY_NAME:TAG
```

**Example:**

```bash
eslavathshivani/workshop:v2
```

- **eslavathshivani** – Docker Hub username / namespace.
- **workshop** – Repository name.
- **v2** – Tag identifying this version.

### Step 5 - Create or Open a Docker Hub Repository

1. Open Docker Hub.
2. Sign in to your account.
3. Open My Hub → Repositories.
4. Create a repository named workshop-app.
5. Select the visibility you need. A public repository can be pulled by anyone; use private visibility for work that should not be public.
<img width="940" height="456" alt="image" src="https://github.com/user-attachments/assets/9c54ef6c-88f5-470f-9df9-e720780d6d8d" />

<img width="940" height="450" alt="image" src="https://github.com/user-attachments/assets/e5f8abd1-7dfa-414d-bb29-4fb4c7542744" />


### Step 6 – Login to Docker Hub Using Git Bash and Tag the Local Image

**Command 1 - Docker Login:**

```bash
docker login -u YOUR_DOCKERHUB_USERNAME
```

**Command 2 - Tag the Local Image:**

```bash
docker tag workshop-app:v2 YOUR_DOCKERHUB_USERNAME/workshop-app:v2
```

**Command 3 - Verify the Image Tag:**

```bash
docker images
```

Logged in to Docker Hub using the username and Personal Access Token (PAT). The local Docker image was tagged with the Docker Hub repository name and version number.


<img width="940" height="421" alt="image" src="https://github.com/user-attachments/assets/b1dd8135-aa94-4a32-a115-162e309c82c9" />

### Step 7 - Push the Image to Docker Hub

**Command:**

```bash
docker push YOUR_DOCKERHUB_USERNAME/workshop-app:v2
```

The docker push command was used to upload the tagged Docker image from the EC2 instance to the Docker Hub repository.

Docker uploaded the image layers and displayed the push completion details.

<img width="940" height="308" alt="image" src="https://github.com/user-attachments/assets/c5ea4a81-30bb-429b-a7b0-966170ec250a" />


### Step 8 - Verify the Image on Docker Hub

1. Open Docker Hub → My Hub → Repositories.
2. Select workshop-app.
3. Open the Tags tab.
4. Confirm that tag v2 is listed.

<img width="940" height="451" alt="image" src="https://github.com/user-attachments/assets/977f8346-9fa2-4b9a-b938-740d14b3a126" />


### Step 9 - Pull the Image

To download the image from Docker Hub to another machine (or after removing the local copy), run:

**Command:**

```bash
docker pull YOUR_DOCKERHUB_USERNAME/workshop-app:v2
```

The docker pull command was used to download the image from Docker Hub to the EC2 instance.

After pulling the image, the available Docker images were checked.

**Command:**

```bash
docker images
```

<img width="940" height="204" alt="image" src="https://github.com/user-attachments/assets/65a131a4-c43f-4138-808c-51e0ccce3e8f" />


### Step 10 – To Remove Local Containers and Images

This fails because docker images prints a formatted table, not just image IDs. Docker tries to interpret column headings and size values as image references. It can also fail when a container still uses an image.

**Command:**

```bash
docker rmi $(docker images)
```

<img width="940" height="272" alt="image" src="https://github.com/user-attachments/assets/0b660655-d215-4c2a-aed2-a3fae3c11b5b" />


### Step 11 - Stop a Running Container

The command expects a container name or ID, not an image tag. For example, workshop-app:v2 is an image reference, not necessarily a container name.

**Command:**

```bash
docker stop CONTAINER_NAME_OR_ID
```
<img width="940" height="155" alt="image" src="https://github.com/user-attachments/assets/710374f8-060f-449a-b9e2-c203266f4a2a" />



## 4. Key Learnings

- Learned how to view and manage Docker images using the docker images command.
- Understood Docker image names, repositories, and version tags.
- Learned how to create a Docker Hub repository and securely log in using a Personal Access Token (PAT).
- Learned how to upload images to Docker Hub using docker push.

## 5. Conclusion

In this session, I learned how to manage Docker images and share them through Docker Hub. I practiced listing local images, creating image tags, logging in securely, and pushing images to a Docker Hub repository. I also learned how to pull images and manage containers and images using Docker commands. This practical session helped me understand how Docker images can be stored, shared, and reused across different environments.
