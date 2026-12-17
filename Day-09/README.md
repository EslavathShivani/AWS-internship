# INTERNSHIP DAILY REPORT

# Day 9 – Apache Maven

**(STU-00045)**

## 1. Concepts Learned

Apache Maven is a build automation and project management tool mainly used for Java projects. It helps developers manage dependencies, compile source code, run tests and package applications.

Maven simplifies the development process by automating repetitive tasks.

### Why is Maven Used?

- To automate the project build process.
- To manage external libraries and dependencies.
- To compile Java source code.
- To execute test cases.
- To package applications into JAR or WAR files.

## 2. Maven Architecture

Maven architecture consists of different components that work together to build and manage Java projects.

### Main Components

**1. Project Object Model (POM)**

- The `pom.xml` file contains project information, dependencies and build configurations.

**2. Local Repository**

- Stores downloaded dependencies and project artifacts on the local machine.

**3. Central Repository**

- A remote repository maintained by Maven that contains commonly used libraries and dependencies.

**4. Remote Repository**

- An additional repository that can be configured to download dependencies.

**5. Build Plugins**

- Plugins perform tasks such as compiling code, running tests and packaging applications.

## 3. Introduction to pom.xml

`pom.xml` stands for Project Object Model. It is the main configuration file of a Maven project.

It contains information about the project and instructions required to build it.

### Important Elements of pom.xml

- **GroupId:** Identifies the organization or group of the project.
- **ArtifactId:** Specifies the project name.
- **Version:** Defines the project version.
- **Dependencies:** Specifies the external libraries required by the project.
- **Packaging:** Defines the output format, such as JAR or WAR.

## 4. Maven Dependencies

Dependencies are external libraries or packages required by a project to perform specific tasks.

Maven automatically downloads and manages these dependencies using the information provided in `pom.xml`.

For example, a Java project may require testing libraries or web application frameworks.

## 5. Different Types of Maven Artifacts

An artifact is a file produced or managed by Maven during the build process.

Common artifact types include:

- **JAR (Java Archive):** Used to package Java classes and resources into a single file.
- **WAR (Web Application Archive):** Used to package Java web applications.
- **EAR (Enterprise Archive):** Used to package enterprise Java applications.
- **POM:** A Maven project configuration artifact.

## 6. Maven Build Lifecycle

Maven follows a predefined sequence of phases called the Build Lifecycle. Each phase performs a specific task during the project build process.

### Important Maven Phases

| Phase | Description |
|---|---|
| validate | Checks whether the project is correct and all required information is available. |
| compile | Compiles the source code. |
| test | Runs the project's test cases. |
| package | Packages the compiled code into a JAR or WAR file. |
| verify | Performs checks to verify the package. |
| install | Installs the package into the local Maven repository. |
| deploy | Publishes the package to a remote repository. |

### Maven Clean Lifecycle

The `clean` phase removes previously generated build files, usually from the `target` directory.

### Common Maven Commands

```bash
mvn clean
mvn validate
mvn compile
mvn test
mvn package
mvn verify
```

## 7. Practical Implementation

### Step 1: Open and Connect to the EC2 Instance

- Opened the AWS EC2 instance.
- Connected to the instance using the terminal.
- Accessed the Linux environment to perform the Maven build and deployment operations.

<img width="1920" height="1080" alt="Screenshot (138)" src="https://github.com/user-attachments/assets/a8e39955-83da-4239-ad29-7ca02345def9" />

<img width="1920" height="1080" alt="Screenshot (140)" src="https://github.com/user-attachments/assets/8947732d-88b1-4baa-85d9-923df20d46e0" />


### Step 2: Navigate to the Workshop Application

Used the following command to enter the application directory:

```bash
cd workshop-app
```

- Navigated to the `workshop-app` project directory.
- Prepared the application for Maven build operations.

**Screenshot 2 – Navigating to Workshop App**

![Workshop App](screenshots/day9-02.png)

### Step 3: Execute Maven Clean

```bash
mvn clean
```

- Removed previously generated build files.
- Prepared the project for a fresh build.
- Observed the **BUILD SUCCESS** message.

<img width="1322" height="972" alt="Screenshot 2026-12-16 155032" src="https://github.com/user-attachments/assets/a79bcc51-776a-4912-87e5-00f8c0944cdb" />


### Step 4: Execute Maven Validate

```bash
mvn validate
```

- Checked the project configuration.
- Verified that the project was ready for the build process.
- Observed the **BUILD SUCCESS** message.

<img width="1215" height="391" alt="Screenshot 2026-12-16 155147" src="https://github.com/user-attachments/assets/dd4df0f6-7805-4f04-ae83-cc84c8a5f4c6" />


### Step 5: Execute Maven Compile

```bash
mvn compile
```

- Compiled the Java source code.
- Checked the compilation output.
- Observed the **BUILD SUCCESS** message.

<img width="1920" height="1080" alt="Screenshot (141)" src="https://github.com/user-attachments/assets/c17caf66-36d3-4e9a-83bf-3f8e5aa70a06" />


### Step 6: Execute Maven Test

```bash
mvn test
```

- Executed the test cases available in the project.
- Observed the execution of approximately 11 tests.
- All tests completed successfully and the build showed **BUILD SUCCESS**.

<img width="1920" height="1080" alt="Screenshot (142)" src="https://github.com/user-attachments/assets/a34afda6-e41f-4f39-a41b-635e240aa9e9" />

<img width="1920" height="1080" alt="Screenshot (143)" src="https://github.com/user-attachments/assets/de4847eb-27e6-4cbd-b090-2510f29da2c8" />


### Step 7: Execute Maven Package

```bash
mvn package
```

- Packaged the compiled Java application.
- Generated the application JAR file.
- Observed the **BUILD SUCCESS** message.

<img width="1920" height="1080" alt="Screenshot (144)" src="https://github.com/user-attachments/assets/60376c5b-651a-4cc3-85fa-b408a98f4637" />

<img width="1920" height="1080" alt="Screenshot (145)" src="https://github.com/user-attachments/assets/69cee4a1-1508-42fc-b0b9-022586cf658a" />


### Step 8: Execute Maven Verify

```bash
mvn verify
```

- Executed the verification phase.
- Checked the generated package.
- Observed the **BUILD SUCCESS** message.

<img width="1920" height="1080" alt="Screenshot (146)" src="https://github.com/user-attachments/assets/c6f90229-db0b-44b3-8c91-0b4787808adb" />

<img width="1920" height="1080" alt="Screenshot (147)" src="https://github.com/user-attachments/assets/509dc017-755b-479d-803a-a61888e1b5a1" />


### Step 9: Navigate to the Target Directory

```bash
cd target
```

- Navigated to the `target` directory.
- Accessed the generated application JAR file named `workshop-app.jar`.


### Step 10: Run the Java Application in the Background

Executed the following command:

```bash
nohup java -jar workshop-app.jar > app.log &
```

Explanation:

- `nohup` – Allows the application to continue running even after the terminal session is closed.
- `java -jar` – Executes the JAR application.
- `workshop-app.jar` – Specifies the application JAR file.
- `> app.log` – Redirects application output to a log file.
- `&` – Runs the application in the background.

After executing the command, a process ID (PID) was displayed.

<img width="1912" height="305" alt="Screenshot 2026-12-16 160225" src="https://github.com/user-attachments/assets/8b4bb965-6286-403c-a2c3-558dcbed879e" />

### Step 11: Access the Application Using Public IP

- Opened the EC2 instance details again.
- Copied the public IP address of the instance.
- Opened Google Chrome.
- Entered the public IP address in the browser.
- Successfully accessed the application and viewed the registration portal.

<img width="1920" height="1080" alt="Screenshot (150)" src="https://github.com/user-attachments/assets/66d6aca9-aede-4baf-ab30-1c787f2de014" />


### Step 12: Check Background Jobs and Application Logs

Executed the following commands:

```bash
jobs
cat app.log
tail app.log
```

- `jobs` – Displays the background jobs running in the current shell.
- `cat app.log` – Displays the contents of the application log file.
- `tail app.log` – Displays the last few lines of the log file.

Used these commands to check the application execution and its logs.

<img width="1920" height="1080" alt="Screenshot (151)" src="https://github.com/user-attachments/assets/8c99740d-ad8a-45c2-8654-254a88c2063f" />


### Step 13: Check Running Processes

```bash
ps
```

- Used the `ps` command to view the running processes.
- Observed the running processes, including Bash, Java and the `ps` command.
- Identified the Java application process.

**Screenshot 13 – Checking Running Processes**

![Running Processes](screenshots/day9-13.png)

### Step 14: Stop the Background Application

First, checked the background jobs:

```bash
jobs
```

Then stopped the running application using:

```bash
kill %1
```

- `kill %1` – Sends a termination signal to background job number 1.
- Stopped the running Java application.
- Verified that the application server was no longer running.

<img width="1571" height="333" alt="Screenshot 2026-12-16 161021" src="https://github.com/user-attachments/assets/db5d9745-40da-4d2e-a787-78b5115592c7" />


### Step 15: Verify That the Server Has Stopped

- Checked the terminal output after stopping the application.
- Verified that the background application had been terminated.
- Confirmed that the server was no longer running.

**Screenshot 15 – Server Stopped**

<img width="1585" height="948" alt="Screenshot 2026-12-16 161041" src="https://github.com/user-attachments/assets/aa25e73a-4f84-45dd-84e8-6086677c091e" />


## 8. Conclusion

Through this practical session, I learned how to use Apache Maven for Java project build automation. I practised different Maven lifecycle commands, including clean, validate, compile, test, package and verify. I also learned how to generate and execute a JAR file, deploy a Java application on an EC2 instance, access it through a public IP address, monitor application logs and manage background processes. This session helped me understand the basic workflow of building and deploying a Java application.
