

# INTERNSHIP DAILY REPORT

# DAY 9 – APACHE MAVEN

**(STU-00045)**

## 1. Objectives

- To understand Apache Maven and its importance in Java projects.
- To study Maven architecture and its components.
- To understand the pom.xml file and dependency management.
- To learn different Maven artifacts and build lifecycle phases.
- To practice common Maven commands for building and packaging Java applications.

## 2. Concepts Learned

### 1. Apache Maven

Learned that Apache Maven is a build automation and project management tool mainly used for Java projects. It automates compilation, testing, dependency management and packaging.

### 2. Maven Architecture

Understood the main components of Maven architecture, including POM, local repository, central repository, remote repository and build plugins.

### 3. Project Object Model (POM)

Learned that the pom.xml file is the main configuration file of a Maven project. It contains project details, dependencies and build configurations.

### 4. Maven Dependencies

Understood how Maven manages external libraries and automatically downloads the required dependencies using the information specified in pom.xml.

### 5. Maven Artifacts

Learned about different artifact formats such as JAR, WAR, EAR and POM and their purposes in Java project development.

### 6. Maven Build Lifecycle

Understood the different build phases, including validate, compile, test, package, verify, install and deploy.

### 7. Maven Clean Lifecycle

Learned how the mvn clean command removes previously generated build files from the target directory.

### 8. Common Maven Commands

Practiced Maven commands such as mvn clean, mvn validate, mvn compile, mvn test, mvn package and mvn verify to perform different build operations.

### 9. Build Automation

Understood how Maven simplifies Java project development by automating repetitive tasks and managing the complete build process.

### 10. Maven Build Lifecycle

1. **Validate:** Checks the project configuration and required information.

2. **Compile:** Compiles the Java source code.

3. **Test:** Executes the project's test cases.

4. **Package:** Packages compiled code into a JAR or WAR file.

5. **Verify:** Checks whether the package meets the required standards.

6. **Install:** Stores the generated package in the local Maven repository.

7. **Deploy:** Publishes the package to a remote repository.

## 3. Practical Implementation

### Step 1 - Open and Connect to the EC2 Instance

- Opened the AWS Management Console.
- Navigated to the EC2 service.
- Selected the running EC2 instance.
- Opened the Connect option and accessed the connection details.


<img width="940" height="367" alt="image" src="https://github.com/user-attachments/assets/e9b250ac-69c0-4dd0-87e9-481403971a4c" />
<img width="940" height="384" alt="image" src="https://github.com/user-attachments/assets/82e5c3b1-8bc6-450a-bc61-91b3cdcdc526" />

### Step 2 - Navigate to the Workshop Application

Used the following command to enter the application directory:

**Command:**

```bash
cd workshop-app
```
<img width="940" height="663" alt="image" src="https://github.com/user-attachments/assets/d4f19bdc-54bb-4b13-afc1-773cda964040" />


### Step 3 - Execute Maven Clean

**Command:**

```bash
mvn clean
```

The mvn clean command was executed to remove previously generated build files from the target directory. This ensures that the project starts with a clean build environment.

<img width="939" height="299" alt="image" src="https://github.com/user-attachments/assets/08980083-6777-4c33-be00-dba949e41e4c" />


The directory contents were also checked after executing the clean command.

**Command:**

```bash
ls
```

**Command:**

```bash
cd ..
```

**Command:**

```bash
ls -la
```

<img width="940" height="360" alt="image" src="https://github.com/user-attachments/assets/f4d035bc-cbd3-42d8-b9e3-bcf33b5b8613" />


### Step 4 - Execute Maven Validate

**Command:**

```bash
mvn validate
```

The mvn validate command was used to check whether the project configuration and required information were correct.

The command executed successfully and displayed the BUILD SUCCESS message.


<img width="940" height="310" alt="image" src="https://github.com/user-attachments/assets/766338be-0653-4d38-9b30-2b92dec86546" />

### Step 5 - Execute Maven Compile

**Command:**

```bash
mvn compile
```

The mvn compile command was used to compile the Java source code of the project.

Maven downloaded the required dependencies, processed the source files and generated the compiled classes.

The compilation process completed successfully.

<img width="940" height="238" alt="image" src="https://github.com/user-attachments/assets/76305ff8-f800-4e84-9f20-f0154538b362" />


### Step 6 - Execute Maven Test

**Command:**

```bash
mvn test
```

The mvn test command was used to execute the test cases available in the Maven project.

Maven performed the required compilation and executed the configured test classes.

The test results were displayed in the terminal, and the build completed successfully.

<img width="940" height="451" alt="image" src="https://github.com/user-attachments/assets/43b45018-5149-4437-aaa0-efccf7541146" />
<img width="940" height="499" alt="image" src="https://github.com/user-attachments/assets/6c250cf6-e924-4d8c-b17e-12fb44b03d3b" />

### Step 7 - Execute Maven Package

**Command:**

```bash
mvn package
```

The mvn package command was used to compile the application, execute the test cases and package the compiled application into a JAR file.

The generated JAR file was stored inside the target directory.

The build completed successfully with the BUILD SUCCESS message.

<img width="940" height="499" alt="image" src="https://github.com/user-attachments/assets/f20d06aa-696c-4759-b68a-b32d460f9b79" />
<img width="940" height="499" alt="image" src="https://github.com/user-attachments/assets/c73f4684-f0c3-4888-880c-0ff0274be40a" />


### Step 8 - Execute Maven Verify

**Command:**

```bash
mvn verify
```

The mvn verify command was used to execute the required verification checks and ensure that the generated package met the project's requirements.

Maven executed the necessary build lifecycle phases and verified the application package.

The verification process completed successfully.


<img width="940" height="499" alt="image" src="https://github.com/user-attachments/assets/e1909d60-d465-4596-b123-f631af33c7f4" />
<img width="940" height="499" alt="image" src="https://github.com/user-attachments/assets/25265827-452f-4d4d-bcd0-5ec6264609e9" />

### Step 9 - Navigate to the Target Directory and Run the Java Application in the Background

First, navigated to the target directory where the generated JAR file was available.

**Command:**

```bash
cd target
```

The Java application was started in the background using the nohup command. The application output was redirected to a log file named app.log.

**Command:**

```bash
nohup java -jar workshop-app.jar > app.log &
```

- `nohup` allows the application to continue running after the terminal session is closed.
- `java -jar` executes the generated JAR file.
- `> app.log` redirects the application output to the log file.
- `&` runs the application in the background.

<img width="940" height="201" alt="image" src="https://github.com/user-attachments/assets/d46da122-4687-4f48-b1e4-643048e05bfd" />

### Step 10 - Access the Application Using Public IP

- Opened Google Chrome.
- Entered the public IP address of the EC2 instance in the browser.
- Accessed the deployed Spring Boot application.
- Verified that the Course Registration Portal was displayed successfully.

**URL Format:**

```text
http://<EC2-PUBLIC-IP>:8081
```

<img width="940" height="499" alt="image" src="https://github.com/user-attachments/assets/8af08a6e-c183-471b-90e2-06ab7c063af1" />


### Step 11 - Check Background Jobs and Application Logs

The following commands were used to check the background jobs and view the application logs.

**Command 1:**

```bash
jobs
```

**Command 2:**

```bash
cat app.log
```

**Command 3:**

```bash
tail app.log
```

- **jobs** – Displays the background jobs running in the current shell.
- **cat app.log** – Displays the contents of the application log file.
- **tail app.log** – Displays the last few lines of the log file.


<img width="940" height="443" alt="image" src="https://github.com/user-attachments/assets/cea90347-60e7-4ec5-a1b4-b57f16495b3f" />

### Step 12 - Check Running Processes and Stop the Background Application

The jobs command was used to identify the background application process.

**Command 1:**

```bash
jobs
```

The kill command was used to stop the background application.

**Command 2:**

```bash
kill %1
```

This command terminates the first background job running in the current shell.


<img width="940" height="249" alt="image" src="https://github.com/user-attachments/assets/a60f0265-db9d-4ecb-ae3b-9a2931400cce" />

### Step 13 - Verify That the Server Has Stopped

- Opened the application URL again in Google Chrome.
- Checked whether the application was accessible.
- The browser displayed the "This site can't be reached" message.
- This confirmed that the background application had been stopped successfully.
<img width="940" height="499" alt="image" src="https://github.com/user-attachments/assets/f2268b8b-72d4-415f-86c8-2d01814339a6" />



## 4. Key Outcomes

- Understood Maven architecture and its components.
- Successfully compiled, tested and packaged a Java application.
- Learned to generate and execute a JAR file.

## 5. Conclusion

Learned the fundamentals of Apache Maven, its architecture, dependency management and build lifecycle. Practiced Maven commands to validate, compile, test, package and verify Java projects. Gained practical knowledge of automating the Java application build process using Maven.
