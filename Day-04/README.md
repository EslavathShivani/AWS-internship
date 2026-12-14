
# INTERNSHIP DAILY REPORT

# DAY 4 – GIT AND GITHUB VERSION CONTROL

**(STU-00045)**

## 1. Aim

To understand Git and GitHub, learn the fundamentals of version control, and explore how source code is tracked, managed, and shared among developers.

## 2. Technical Concepts and Fundamentals

### Introduction to Git and GitHub

Git is a distributed version control system used to track changes in source code and manage project files. It allows developers to maintain different versions of a project, compare changes, and restore previous versions whenever required.

GitHub is a cloud-based platform used to host Git repositories online. It helps developers store, manage, share, and collaborate on projects with other team members.

### Features of Git and GitHub

- Tracks changes made to project files.
- Maintains the history of code modifications.
- Supports collaboration among developers.
- Helps manage and share project code online.

### Version Control System (VCS)

A Version Control System (VCS) is a software tool that records changes made to files over time. It helps developers track modifications, maintain different versions, and restore previous versions of a project when needed.

### Types of Version Control Systems

1. **Local Version Control System:** Maintains different versions of files on a local computer.

2. **Centralized Version Control System (CVCS):** Stores project versions on a central server, which multiple developers access.

3. **Distributed Version Control System (DVCS):** Provides each developer with a complete copy of the repository, including its history.

### Advantages of Version Control System

- Tracks file modifications.
- Maintains project history.
- Supports teamwork and collaboration.
- Helps recover previous versions.
- Reduces the risk of losing project changes.

### Git Workflow – Four Stages

Git follows a workflow consisting of four main stages:

![Git and GitHub Version Control Workflow](images/git-workflow.png)

**Figure: Git and GitHub Version Control Workflow**

#### 1. Working Directory

The working directory is where project files are created, modified, and deleted. All changes are initially made in this area.

#### 2. Staging Area

The staging area contains selected files or changes that are prepared for the next commit. The git add command is used to move changes from the working directory to the staging area.

#### 3. Local Repository

The local repository stores the committed changes on the user's computer. The git commit command saves the staged changes in the local Git repository.

#### 4. Remote Repository

The remote repository stores project files and their version history online using platforms such as GitHub. It allows developers to share code and collaborate with others.

### Git Commands

| S.No. | Command | Description |
|---|---|---|
| 1 | `git init` | Initializes a new Git repository. |
| 2 | `git status` | Displays the current status of the working directory. |
| 3 | `git add index.html` | Adds the specified file to the staging area. |
| 4 | `git add .` | Adds all modified and untracked files to the staging area. |
| 5 | `git commit -m "message"` | Saves staged changes in the local repository. |
| 6 | `git log` | Displays the commit history. |
| 7 | `git log --oneline` | Displays commit history in a short format. |
| 8 | `git remote -v` | Displays the configured remote repository URLs. |
| 9 | `git remote add origin URL` | Connects the local repository to a remote repository. |
| 10 | `git push` | Uploads committed changes to the remote repository. |
| 11 | `git push -u origin main` | Pushes changes and sets the upstream branch. |
| 12 | `git pull` | Fetches and integrates changes from a remote repository. |
| 13 | `git clone URL` | Copies a remote repository to the local system. |
| 14 | `git branch` | Displays the available branches. |
| 15 | `git checkout branch-name` | Switches to another branch. |
| 16 | `git diff` | Displays changes made to files. |
| 17 | `git rm filename` | Removes a tracked file from the repository. |
| 18 | `git show` | Displays information about a commit. |
| 19 | `git fetch` | Downloads updates from a remote repository. |
| 20 | `git config --list` | Displays the configured Git settings. |

## 3. Practical Implementation

### Step 1 - Creating a New Project Folder Named Day-04-Git-Practice

![Step 1](images/Screenshot-01.png)

### Step 2 - Opening the Day-04-Git-Practice Folder in Visual Studio Code

![Step 2](images/Screenshot-02.png)

### Step 3 - Initializing a Git Repository Using the git init Command

![Step 3](images/Screenshot-03.png)

### Step 4 - Checking Repository Status Using the git status Command

![Step 4](images/Screenshot-04.png)

### Step 5 - Adding the index.html File to the Staging Area Using the git add Command

![Step 5](images/Screenshot-05.png)

### Step 6 - Committing Changes to the Local Repository Using the git commit Command

![Step 6](images/Screenshot-06.png)

### Step 7 - Creating a New GitHub Repository Named Day-04-Git-Practice

![Step 7](images/Screenshot-07.png)

### Step 8 - Connecting the Local Git Repository to GitHub and Verifying the Remote Repository URL

![Step 8](images/Screenshot-08.png)

### Step 9 - Pushing Project Files to GitHub Using the git push Command

![Step 9](images/Screenshot-09.png)

## 4. Result

Successfully completed the practical on Git and GitHub version control. Learned to create and initialize a Git repository, check file status, add files to the staging area, and save changes using commit commands. Also understood how to connect a local repository to GitHub and upload project files using push commands. Practiced essential Git commands and understood their role in managing project versions.

## 5. Conclusion

Through this practical, I gained a clear understanding of Git and GitHub and their importance in software development. Learned how a Version Control System helps maintain project history, track modifications, and manage different versions of files.

Understood the complete Git workflow, including the working directory, staging area, local repository, and remote repository. Also learned how developers can use GitHub to store projects online, share code, and collaborate with team members. This practical improved my knowledge of version control and provided hands-on experience with commonly used Git commands.

## 7. Key Learning Outcomes

1. Understood the concepts of Git, GitHub, and Version Control Systems.

2. Learned to initialize and manage Git repositories.

3. Gained knowledge of staging and committing changes.

4. Learned to connect local repositories with remote GitHub repositories.

5. Understood how to upload, download, and manage project files using Git commands.
