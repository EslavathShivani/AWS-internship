
# INTERNSHIP DAILY REPORT

# DAY 6 – GIT BRANCHING AND BRANCH MANAGEMENT

**(STU-00045)**

## 1. OBJECTIVE

The objective of Day 6 was to understand Git Branching and learn how to create, manage, and switch between different branches in a Git repository.

The practical session focused on creating feature branches, performing commits independently, switching between branches, and understanding how Git maintains separate development environments for different features.

## 2. Concepts Learned

- **Introduction to Git Branching:** Understanding the concept of branching in Git and how it allows developers to work on different features independently without affecting the main project.

- **Understanding Git Repository and Commit History:** Learning how Git maintains a record of project changes through commits and how previous versions can be tracked using commit history.

- **Viewing Commit History:** Exploring the git log command to view detailed commit information, including commit IDs, author details, dates, and commit messages. Also understanding simplified history using git log --oneline.

- **Branch Creation and Management:** Learning how to create new branches using the git branch command and how multiple branches can be maintained within a single repository.

- **Switching Between Branches:** Practicing the git switch command to move between the main branch and feature branches and understanding how the active branch is identified.

- **Understanding the Main Branch:** Learning the role of the main branch as the primary development branch, which generally contains the stable version of the project.

- **Feature Branch Development:** Understanding the purpose of feature branches and creating separate branches such as feature-about and feature-contact to organize individual development tasks.

- **File Creation and Management in Branches:** Practicing the creation of HTML files inside a feature branch, adding content to the files, and verifying the contents using commands such as cat and ls.

- **Working Directory and Repository Status:** Understanding how Git identifies newly created or modified files and checking the current repository status using the git status command.

- **Staging Changes:** Learning the purpose of the staging area and adding newly created files using the git add command before committing them.

- **Committing Changes in Feature Branches:** Practicing the git commit command to save changes with meaningful commit messages and understanding how commits are recorded in a particular branch.

- **Branch Isolation:** Understanding how changes committed in one branch remain separate from another branch until they are merged. This was demonstrated by switching between main and feature-about.

- **Branch Verification:** Listing all available branches using git branch, identifying the active branch using the asterisk symbol, and verifying successful branch switching.

- **Repository Navigation Using Linux Commands:** Using basic terminal commands such as pwd, ls, and cat to navigate the working directory, list files, and view file contents.

- **Understanding Git Branching Workflow:** Learning the basic workflow of creating a branch, switching between branches, making changes, staging files, committing changes, and verifying branch-specific updates.

## 3. Practical Implementation

### 1. Repository Verification and Commit History

#### 1.1 Checking the Current Working Directory

The pwd command was used to identify the current working directory in which the Git repository was created.

Command: pwd

#### 1.2 Verifying Git Repository Status

The git status command was used to check the current status of the repository and identify whether any changes were pending.

Command: git status

#### 1.3 Identifying the Active Branch

The git branch --show-current command was used to identify the currently active branch in the Git repository.

Command: git branch --show-current

#### 1.4 Displaying the Commit History

The git log --oneline command was used to display the commit history in a simplified format, showing commit IDs and their corresponding commit messages.

Command: git log --oneline

<img width="1920" height="484" alt="day6-1" src="https://github.com/user-attachments/assets/2117e61c-8e79-4db6-855f-6b6dab801dc6" />


**Result:** The working directory, repository status, active branch, and initial commit history were successfully verified.

### 2. Viewing Detailed and Simplified Git History

#### 2.1 Displaying Detailed Commit History

The git log command was used to view complete information about the commits, including commit IDs, author details, dates, and commit messages.

Command: git log

#### 2.2 Displaying Simplified Commit History

The git log --oneline command was used to display commits in a shorter and more readable format.

Command: git log --oneline

This command helps to quickly understand the sequence of commits made in the repository.

<img width="1932" height="302" alt="day6-2" src="https://github.com/user-attachments/assets/f43eb409-4369-494f-afe4-3fc410243313" />


**Result:** Both detailed and simplified commit histories were successfully displayed using Git commands.

### 3. Creating and Switching to a Feature Branch

#### 3.1 Listing Existing Branches

The git branch command was used to display all the available branches in the repository. Initially, only the main branch was available.

Command: git branch

#### 3.2 Creating a New Branch

A new branch named feature-about was created using the following command.

Command: git branch feature-about

#### 3.3 Verifying the Newly Created Branch

The following command was executed to verify whether the new branch was successfully created.

Command: git branch

#### 3.4 Switching to the Feature Branch

The git switch command was used to change the active branch from main to feature-about.

Command: git switch feature-about

#### 3.5 Checking the Active Branch

The following command was used to verify the currently active branch. The asterisk (*) symbol indicates the active branch.

Command: git branch

<img width="1932" height="404" alt="day6-3" src="https://github.com/user-attachments/assets/1247917a-f98f-4b8d-a31b-a48b510e1d8f" />


**Result:** The feature-about branch was successfully created, verified, and activated.

### 4. Creating and Checking the About HTML File

#### 4.1 Creating an HTML File

After switching to the feature-about branch, an HTML file named about.html was created using the following command.

Command: echo "<h1>About Us</h1>" > about.html

#### 4.2 Adding Content to the HTML File

An additional paragraph was added to the HTML file using the append (>>) operator.

Command: echo "<p>GIR Internship. Day-06, Git Branching.</p>" >> about.html

#### 4.3 Viewing the File Contents

The cat command was used to display and verify the contents of the newly created HTML file.

Command: cat about.html

#### 4.4 Checking Repository Status

The git status command was used to check the repository status and identify the newly created file as an untracked file.

Command: git status

<img width="1920" height="478" alt="day6-4" src="https://github.com/user-attachments/assets/cae7f72b-6d40-4c4a-a282-74395849aa4f" />


**Result:** The about.html file was successfully created in the feature-about branch, and its contents and repository status were verified.

### 5. Staging, Committing and Verifying Branch Isolation

#### 5.1 Adding the File to the Staging Area

The git add command was used to move the newly created about.html file into the staging area before committing the changes.

Command: git add about.html

#### 5.2 Committing the Changes

The git commit command was used to save the staged changes in the feature-about branch with a meaningful commit message.

Command: git commit -m "Add about page"

#### 5.3 Verifying the Updated Commit History

The updated commit history was checked using the following command to verify that the new commit was successfully recorded.

Command: git log --oneline

#### 5.4 Switching to the Main Branch

The repository was switched back to the main branch to verify whether the changes made in the feature branch were isolated.

Command: git switch main

#### 5.5 Checking Files in the Main Branch

The ls command was used to list the files available in the main branch. The about.html file was not present, demonstrating branch isolation.

Command: ls

#### 5.6 Verifying Main Branch Commit History

The commit history of the main branch was checked to understand the commits available in that branch.

Command: git log --oneline

#### 5.7 Switching Back to the Feature Branch

The repository was switched back to the feature-about branch to verify the files created in that branch.

Command: git switch feature-about

#### 5.8 Verifying Feature Branch Files

The following command was used to list the files available in the feature branch. The about.html file was present in this branch.

Command: ls

<img width="1920" height="683" alt="day6-5" src="https://github.com/user-attachments/assets/5458ae85-7df8-45dd-9663-f7313364619a" />


**Result:** The changes committed in the feature-about branch remained separate from the main branch, demonstrating the concept of branch isolation in Git.

### 6. Creating and Verifying the Contact Feature Branch

#### 6.1 Switching to the Main Branch

Before creating another feature branch, the repository was switched back to the main branch.

Command: git switch main

#### 6.2 Creating and Switching to a New Branch

A new branch named feature-contact was created, and the repository was switched to it using a single command.

Command: git switch -c feature-contact

#### 6.3 Verifying All Available Branches

The git branch command was used to list all the available branches in the repository.

Command: git branch

<img width="1920" height="556" alt="day6-6" src="https://github.com/user-attachments/assets/b9febc08-2af5-425c-b236-32ac4c7440e2" />


**Result:** The feature-contact branch was successfully created and activated. All three branches were verified in the repository.

## 4. KEY LEARNINGS

1. Understood the concept of Git branching and its importance in version control.

2. Learned how to create, list, and switch between different branches using Git commands.

3. Understood the role of the main branch and feature branches in project development.

4. Learned how to view detailed and simplified commit histories using git log and git log --oneline.

5. Practiced creating HTML files inside feature branches using Linux commands.

6. Learned how to stage files using git add and save changes using git commit.

7. Understood branch isolation and how changes in one branch remain separate from another branch until merged.

8. Learned to verify repository status and active branches using Git commands.

9. Practiced creating and managing multiple feature branches such as feature-about and feature-contact.

10. Improved practical knowledge of Git version control and Linux terminal commands.

## 5. CONCLUSION

The Day 6 session provided practical knowledge of Git branching and branch management. Different Git commands were used to create branches, switch between branches, manage files, stage changes, and commit updates. The practical implementation of feature-about and feature-contact helped demonstrate branch isolation and the importance of feature branches in software development. Overall, the session improved understanding of Git workflows and version control practices used in collaborative software development.
