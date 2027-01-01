
# INTERNSHIP DAILY REPORT

# Day 26 – Nexus Repository Manager

**(STU-00045)**

## 1. Objective

To learn about Nexus Repository Manager and understand how it is used to store and organize software components. To explore different repository types, artifact handling and dependency management. To understand how Nexus works with Jenkins to support automated software development and deployment.

## 2. Concepts Learned

### 1. Overview of Nexus Repository Manager

Nexus Repository Manager is a tool used to manage and store software packages, libraries and build files. It acts as a central storage location where developers can maintain and access required software components. It helps teams reuse dependencies instead of downloading them repeatedly. It is also useful in managing artifacts during the software development process.

### 2. Types of Repositories

Nexus mainly supports three types of repositories: Hosted, Proxy and Group.

- **Hosted Repository:** Used to store packages and artifacts created by the development team.
- **Proxy Repository:** Connects to external repositories and stores downloaded dependencies locally for future use.
- **Group Repository:** Combines multiple repositories and provides a single URL to access their contents.

These repositories help organize software components and make dependency access easier.

### 3. Repository Configuration and Management

Nexus provides a dashboard to manage repositories and their stored components. We learned about creating repositories, configuring repository settings and accessing repository URLs. It also provides options to upload and download artifacts. User permissions can be configured to control who can access or modify repository contents.

### 4. Connecting Nexus with Jenkins

Nexus can work together with Jenkins to manage artifacts created during application builds. Jenkins can upload generated build files to Nexus for storage. The stored artifacts can later be accessed for testing and deployment. This integration helps automate the movement of software components through CI/CD pipelines.

### 5. Role of Nexus in DevSecOps

Nexus helps maintain a central location for software packages and dependencies. It supports version management and reduces dependency duplication. Access permissions help protect stored artifacts from unauthorized users. It also supports software supply-chain management by helping teams manage the components used in their applications.

## 3. Practical Implementation

### Step 1 – Prepare the EC2 Environment

I connected to the Ubuntu EC2 instance and updated the package index and installed packages. This ensured that the environment was ready for the required installations.

**Command:**

```bash
sudo apt update
```

<img width="940" height="1024" alt="image" src="https://github.com/user-attachments/assets/8f5341bc-947e-4f25-94e5-9677b5a339a5" />


### Step 2 - Install the Required Java Versions

Nexus and the Spring Boot application were configured to use separate Java runtimes.

First, I installed OpenJDK 25 for Nexus:

**Commands:**

```bash
sudo apt install openjdk-25-jdk-headless -y
```

```bash
java -version
```

Next, I installed OpenJDK 21 for the Spring Boot application:

```bash
sudo apt install openjdk-21-jdk -y
```

```bash
/usr/lib/jvm/java-21-openjdk-amd64/bin/java -version
```
<img width="940" height="609" alt="image" src="https://github.com/user-attachments/assets/0f2c4f36-8c0c-4b6f-8b3a-f2e59702012a" />

<img width="940" height="166" alt="image" src="https://github.com/user-attachments/assets/fe263e35-c50f-4a68-b80d-292d7c3368b0" />


### Step 3 - Download and Extract Nexus

I moved to the /opt directory, downloaded the Nexus Repository Manager archive, and extracted it.

**Commands:**

```bash
cd /opt
```

```bash
sudo wget https://download.sonatype.com/nexus/3/nexus-3.92.2-01-linux-x86_64.tar.gz
```

```bash
sudo tar -zxvf nexus-3.92.2-01-linux-x86_64.tar.gz
```

```bash
sudo mv /opt/nexus-3.92.2-01 /opt/nexus
```
<img width="940" height="438" alt="image" src="https://github.com/user-attachments/assets/5e315565-544a-4e4c-bff5-fd7429a8fcb4" />


<img width="940" height="372" alt="image" src="https://github.com/user-attachments/assets/016cef57-c425-4bed-85c0-430e56971874" />
<img width="940" height="869" alt="image" src="https://github.com/user-attachments/assets/cf49f3a6-9190-49e5-8107-f9bb4f04ff04" />
<img width="929" height="103" alt="image" src="https://github.com/user-attachments/assets/eb442076-c478-4ead-be4d-91548b742fdf" />

### Step 4 - Create a Dedicated Nexus User

Instead of running Nexus with root privileges, I created a dedicated system user named nexus.

**Commands:**

```bash
sudo useradd -r -d /opt/nexus -s /bin/false nexus
```

```bash
getent passwd
```
<img width="908" height="826" alt="image" src="https://github.com/user-attachments/assets/8ad8c8cf-f5e2-4440-8eaf-7600c6c4dc37" />

I assigned ownership of the Nexus installation and work directories to this user:

**Commands:**

```bash
sudo chown -R nexus:nexus /opt/nexus
```

```bash
sudo chown -R nexus:nexus /opt/sonatype-work
```

I also configured Nexus to run under the dedicated account:

**Command:**

```bash
echo 'run_as_user="nexus"' | sudo tee /opt/nexus/bin/nexus.rc
```

<img width="940" height="113" alt="image" src="https://github.com/user-attachments/assets/2d4ce234-0c73-4166-a481-5a1a8b75c44d" />


### Step 5 - Configure Nexus JVM Settings

I opened the Nexus JVM options file:

**Command:**

```bash
sudo nano /opt/nexus/bin/nexus.vmoptions
```

I configured the memory allocation and the required JVM options for the instance. The memory settings used were:

```text
-Xms1200m
-Xmx1200m
-XX:MaxDirectMemorySize=2g
```

The remaining options in the file were retained/configured as required by the Nexus setup. These settings define the JVM memory allocation and runtime behaviour for the Nexus process.

<img width="940" height="733" alt="image" src="https://github.com/user-attachments/assets/e2af7af6-0ec8-448e-9626-6c657a462659" />

### Step 6 - Configure Nexus as a Systemd Service

To manage Nexus through Ubuntu's service manager, I created a systemd service file:

**Command:**

```bash
sudo nano /etc/systemd/system/nexus.service
```

**Configuration:**

```ini
[Unit]
Description=Nexus Repository Manager
After=network.target

[Service]
Type=forking
LimitNOFILE=65536
User=nexus
Group=nexus
ExecStart=/opt/nexus/bin/nexus start
ExecStop=/opt/nexus/bin/nexus stop
Restart=on-failure

[Install]
WantedBy=multi-user.target
```

<img width="940" height="364" alt="image" src="https://github.com/user-attachments/assets/ba92a1c3-c0a1-4ec0-a85d-ddb0dcb3ec77" />


### Step 7 - Open application.properties

On your EC2 terminal, go to your application directory:

**Commands:**

```bash
cd ~/workshop_app
```

```bash
nano src/main/resources/application.properties
```

Change the server port:

Find this line:

```properties
server.port=8081
```

Change it to:

```properties
server.port=8083
```

Keep the other application settings unchanged.

<img width="940" height="77" alt="image" src="https://github.com/user-attachments/assets/f42b39df-8ec5-4b9d-b123-dff059003989" />

<img width="940" height="413" alt="image" src="https://github.com/user-attachments/assets/1f45ec2c-1a7d-4ee6-8e68-b7330e055535" />

### Step 8 - Enable and Start the Nexus Service

After creating the service file, I reloaded systemd so it could recognise the new service. I then enabled and started Nexus.

**Commands:**

```bash
sudo systemctl daemon-reload
```

```bash
sudo systemctl enable nexus
```

```bash
sudo systemctl start nexus
```

```bash
sudo systemctl status nexus
```

<img width="940" height="385" alt="image" src="https://github.com/user-attachments/assets/5a16f5f1-24b2-4523-8493-831ac9b33e3c" />


### Step 9 - Access the Nexus Web Interface

Once Nexus was running, I opened the following address in a browser:

```text
http://<EC2-Public-IP>:8081
```
<img width="940" height="471" alt="image" src="https://github.com/user-attachments/assets/2f8dec43-5f72-41b8-aba7-ffad0fee2c47" />



### Step 10 - Retrieve the Initial Administrator Password

Nexus generated an initial administrator password during installation. I retrieved it from the server using:

**Command:**

```bash
cat /opt/sonatype-work/nexus3/admin.password
```

<img width="940" height="471" alt="image" src="https://github.com/user-attachments/assets/e6d45995-ccfa-423b-8159-f2492a073263" />

<img width="940" height="113" alt="image" src="https://github.com/user-attachments/assets/567723f2-b7bc-46b6-af33-ef140123c948" />
<img width="940" height="470" alt="image" src="https://github.com/user-attachments/assets/50655941-7bf4-4d6a-824f-eb43bbcfb98e" />
<img width="940" height="548" alt="image" src="https://github.com/user-attachments/assets/d77d4591-cf53-46ae-b50f-9bd861e25a38" />
<img width="940" height="548" alt="image" src="https://github.com/user-attachments/assets/a8b90e2a-9c99-48f8-832f-40ad45809cea" />

## Creating a Repository and Deploying Artifacts

### Step 11 - Updating the Maven Repository Configuration

Maven is a build automation and dependency management tool used for Java-based projects. It can communicate with Nexus to upload application artifacts and retrieve dependencies from configured repositories.

The project configuration file is opened using the Nano editor to add the required Nexus repository configuration.

**Command:**

```bash
nano pom.xml
```

The repository details are added to the project configuration so that Maven can identify the destination for deploying the generated artifacts.

**Configuration:**

```xml
<distributionManagement>

    <repository>
        <id>nexus-releases</id>
        <name>Nexus Release Repository</name>
        <url>http://<EC2-Public-IP>:8081/repository/maven-releases/</url>
    </repository>

    <snapshotRepository>
        <id>nexus-snapshots</id>
        <name>Nexus Snapshot Repository</name>
        <url>http://<EC2-Public-IP>:8081/repository/maven-snapshots/</url>
    </snapshotRepository>

</distributionManagement>
```

After updating the configuration, the file is saved. This allows Maven to use the configured repository when the deployment command is executed.

<img width="940" height="1021" alt="image" src="https://github.com/user-attachments/assets/e1b30bf5-182c-4389-9f6c-82aeebe3ca9c" />


### Step 12 - Configure the Maven Authentication

I opened Maven's user-level settings file:

**Command:**

```bash
nano ~/.m2/settings.xml
```

To check the configuration:

```bash
cat ~/.m2/settings.xml
```

The `<id>` values in settings.xml match the repository IDs defined in pom.xml. Maven uses these matching entries when authenticating with Nexus.

<img width="940" height="390" alt="image" src="https://github.com/user-attachments/assets/9249e99d-4815-4456-962e-c4c5a7d652a4" />
<img width="940" height="390" alt="image" src="https://github.com/user-attachments/assets/0ee1c3b6-3239-4daa-b4f8-3c63331b032f" />


### Step 13 - Deploy the Spring Boot Artifact

I moved to the Spring Boot project directory.

I then executed the Maven deployment command:

**Command:**

```bash
mvn clean deploy -DskipTests
```
<img width="940" height="819" alt="image" src="https://github.com/user-attachments/assets/bb0faaed-c90e-45cd-a352-8f4c6df6d8a3" />


### Step 14 - Verify the Uploaded Artifact in Nexus

Finally, I returned to the Nexus web interface and opened the Browse section. I checked the relevant hosted repository:

- **maven-releases** for release versions.
- **maven-snapshots** for snapshot versions.

I verified that the Spring Boot artifact was listed in the repository after the Maven deployment completed.

<img width="940" height="471" alt="image" src="https://github.com/user-attachments/assets/126048c6-3443-4c62-9755-36ec43dc4a1d" />


## 4. Key Learnings

- A repository manager provides a central location to store and retrieve build artifacts.
- Maven's distributionManagement section identifies the destination repository for deployment.
- Maven's settings.xml stores server authentication details that correspond to repository IDs in the project configuration.
- Release and snapshot artifacts can be maintained in separate hosted repositories.

## 5. Conclusion

During this practical, I learned how to configure Nexus Repository Manager and integrate it with a Maven project. I configured repository credentials using settings.xml and connected Maven to the Nexus release and snapshot repositories. I also understood how Maven deploys project artifacts to a centralized repository and how to troubleshoot authentication errors.
