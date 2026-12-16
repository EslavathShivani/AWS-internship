
# INTERNSHIP DAILY REPORT

# DAY 7 – GIT MERGING AND CONFLICT RESOLUTION

**(STU-00045)**

## 1. OBJECTIVE

To understand the concept of Git merging and conflict resolution, learn how to combine changes from different branches, identify merge conflicts, and resolve them using Git commands.

## 2. INTRODUCTION

Git merging is the process of combining changes from two different branches into a single branch. It is an important feature of version control systems that allows multiple developers to work on different features simultaneously and integrate their changes into a common codebase.

Merge conflicts occur when Git cannot automatically combine changes made to the same part of a file in different branches. These conflicts must be resolved manually before completing the merging process.

## 3. CONCEPTS LEARNED

### 3.1 Git Merging

Git merging combines the changes from one branch into another branch. It helps integrate different development tasks while maintaining the project history.

### 3.2 Types of Git Merging

**1. Fast-Forward Merge**

A fast-forward merge occurs when the target branch has no new commits since the source branch was created. Git simply moves the branch pointer forward.

**2. Three-Way Merge**

A three-way merge occurs when both branches have new commits. Git uses their common ancestor and the latest commits from both branches to combine the changes.

### 3.3 Merge Conflict

A merge conflict occurs when Git cannot automatically combine changes made in different branches, particularly when modifications affect the same lines of a file.

### 3.4 Conflict Resolution

Conflict resolution is the process of manually reviewing conflicting changes, selecting or combining the required content, and completing the merge.

## 4. PRACTICAL IMPLEMENTATION

### 1. Repository Verification and Commit History

#### 1.1 Checking the Current Working Directory

The pwd command was used to identify the current working directory in which the Git repository was created.

**Command:**

```bash
pwd
```

#### 1.2 Verifying Git Repository Status

The git status command was used to check the current status of the repository and identify whether any changes were pending.

**Command:**

```bash
git status
```

#### 1.3 Identifying the Active Branch

The git branch --show-current command was used to identify the currently active branch in the Git repository.

**Command:**

```bash
git branch --show-current
```

#### 1.4 Displaying the Commit History

The git log --oneline command was used to display the commit history in a compact format, showing the commit IDs and their corresponding messages.

**Command:**

```bash
git log --oneline
```

<img width="940" height="327" alt="image" src="https://github.com/user-attachments/assets/c587e834-26f0-4fc6-871f-f020102351d8" />


### 2. Creating and Committing the Contact Page

#### 2.1 Switching to the Feature Branch

The git switch command was used to move from the current branch to the feature-contact branch to create and develop a new contact page.

**Command:**

```bash
git switch feature-contact
```

#### 2.2 Creating the Contact HTML File

The echo command was used to create a new HTML file named contact.html and add the required heading and paragraph content.

**Commands:**

```bash
echo "<h1>Contact Us</h1>" > contact.html
echo "<p>GIR Internship. Day-07, Git Merging.</p>" >> contact.html
```

#### 2.3 Verifying the Contact Page Content

The cat command was used to display the contents of the contact.html file and verify that the required content was added successfully.

**Command:**

```bash
cat contact.html
```

#### 2.4 Staging and Committing the Changes

The git add command was used to add the contact.html file to the staging area. The git commit command was then used to save the changes with an appropriate commit message.

**Commands:**

```bash
git add contact.html
git commit -m "Add contact page"
```

<img width="940" height="457" alt="image" src="https://github.com/user-attachments/assets/1a30d834-e578-4c68-bdfe-67da21833484" />


### 3. Performing Fast-Forward Merge

#### 3.1 Switching to the Main Branch

The git switch command was used to switch from the feature branch to the main branch before performing the merge operation.

**Command:**

```bash
git switch main
```

#### 3.2 Merging the Feature-About Branch

The git merge command was used to merge the feature-about branch into the main branch. Git performed a fast-forward merge by moving the main branch pointer forward to the latest commit of the feature branch.

**Command:**

```bash
git merge feature-about
```

#### 3.3 Verifying the Merged Files

The ls command was used to list the files available in the main branch and verify that the merged files were present.

**Command:**

```bash
ls
```

#### 3.4 Verifying the About Page Content

The cat command was used to display the contents of the about.html file and confirm that the changes were successfully merged.

**Command:**

```bash
cat about.html
```

<img width="940" height="547" alt="image" src="https://github.com/user-attachments/assets/e88c7493-f3ab-4fd9-9dc6-734c7adb587b" />


### 4. Performing Non-Fast-Forward Merge

#### 4.1 Verifying the Active Branch

The git branch --show-current command was used to confirm that the currently active branch was main before performing the merge operation.

**Command:**

```bash
git branch --show-current
```

#### 4.2 Merging the Feature-Contact Branch

The git merge command was used to merge the feature-contact branch into the main branch. Since both branches contained independent commits, Git performed a three-way merge and created a separate merge commit using the ORT strategy.

**Command:**

```bash
git merge feature-contact -m "Merge branch 'feature-contact' into main"
```

#### 4.3 Verifying the Merged Files

The ls command was used to list the files in the main branch and verify the presence of the merged HTML files.

**Command:**

```bash
ls
```

#### 4.4 Verifying the HTML File Contents

The cat command was used to display the contents of both about.html and contact.html files to confirm that the changes from the feature branches were successfully integrated.

**Commands:**

```bash
cat about.html
cat contact.html
```

<img width="940" height="537" alt="image" src="https://github.com/user-attachments/assets/7dec56cb-ce29-430b-8842-3edaf82d926b" />


### 5. Verifying Merge Commit and Parent History

#### 5.1 Viewing the Graphical Commit History

The git log command was used to display the commit history along with branch information and merge relationships in a graphical format.

**Command:**

```bash
git log --oneline --graph --decorate --all
```

#### 5.2 Displaying Merge Commit Details

The following command was used to identify the merge commit hash and its parent commit hashes.

**Command:**

```bash
git log -1 --pretty=format:"Merge commit: %h%nParents: %p%n"
```

#### 5.3 Identifying the First Parent Commit

The git show command was used to display the first parent commit of the current merge commit.

**Command:**

```bash
git show --no-patch --oneline HEAD^1
```

#### 5.4 Identifying the Second Parent Commit

The following command was used to display the second parent commit associated with the merge operation.

**Command:**

```bash
git show --no-patch --oneline HEAD^2
```

#### 5.5 Finding the Common Ancestor

The git merge-base command was used to identify the common ancestor shared by the two parent commits.

**Command:**

```bash
git merge-base HEAD^1 HEAD^2
```

<img width="940" height="459" alt="image" src="https://github.com/user-attachments/assets/ae44dff3-f93c-4a70-96ed-28929c40ee51" />


### 6. Deleting Merged Feature Branches

#### 6.1 Removing the Merged Feature Branches

After successfully merging the feature branches, the git branch -d command was used to delete the feature-about and feature-contact branches from the local repository.

**Command:**

```bash
git branch -d feature-about feature-contact
```

#### 6.2 Verifying the Available Branches

The git branch command was used to display the remaining branches in the repository and verify that the merged feature branches had been deleted.

**Command:**

```bash
git branch
```

After deleting the merged feature branches, only the main branch remained in the repository.

<img width="940" height="308" alt="image" src="https://github.com/user-attachments/assets/d0c67713-c3d3-42a8-99a7-6b0b9488bc05" />

### 7. Creating a Team File and Performing Initial Commit

#### 7.1 Creating the Team File

The echo command was used to create a new file named team.txt on the main branch and add the initial project details.

**Commands:**

```bash
echo "Team Project" > team.txt
echo "Project Lead: To be decided" >> team.txt
echo "Status: Planning" >> team.txt
```

#### 7.2 Verifying the Team File Content

The cat command was used to display the contents of team.txt and verify that the project details were added correctly.

**Command:**

```bash
cat team.txt
```

#### 7.3 Adding the File to the Staging Area

The git add command was used to move the newly created team.txt file into the staging area.

**Command:**

```bash
git add team.txt
```

#### 7.4 Committing the Team File

The git commit command was used to save the newly created file in the local repository with an appropriate commit message.

**Command:**

```bash
git commit -m "Add team file"
```

<img width="940" height="755" alt="image" src="https://github.com/user-attachments/assets/17ce1ab8-98f6-4642-b80c-39b1594a0518" />

### 8. Creating Branch-A and Modifying the Project Lead

#### 8.1 Creating Branch-A

The git switch -c command was used to create a new branch named branch-A and switch to it for making changes to the team file.

**Command:**

```bash
git switch -c branch-A
```

#### 8.2 Updating the Project Lead

The sed command was used to modify the project lead's name from "To be decided" to "Asha" in the team.txt file.

**Command:**

```bash
sed -i 's/Project Lead: To be decided/Project Lead: Asha/' team.txt
```

#### 8.3 Verifying the Modified File

The cat command was used to display the updated contents of team.txt and verify the modified project lead information.

**Command:**

```bash
cat team.txt
```

#### 8.4 Staging and Committing the Changes

The modified file was added to the staging area using git add and committed using git commit with a suitable commit message.

**Commands:**

```bash
git add team.txt
git commit -m "Set project lead to Asha"
```

<img width="940" height="517" alt="image" src="https://github.com/user-attachments/assets/74ec1952-f2de-4921-8a33-b1389bbf232e" />


### 9. Creating Branch-B and Generating a Merge Conflict

#### 9.1 Switching Back to the Main Branch

The git switch command was used to return to the main branch before creating another feature branch.

**Command:**

```bash
git switch main
```

#### 9.2 Creating Branch-B

The git switch -c command was used to create a second branch named branch-B and switch to it.

**Command:**

```bash
git switch -c branch-B
```

#### 9.3 Modifying the Project Lead

The sed command was used to change the project lead from "To be decided" to "Ravi" in the team.txt file.

**Command:**

```bash
sed -i 's/Project Lead: To be decided/Project Lead: Ravi/' team.txt
```

#### 9.4 Staging and Committing Branch-B Changes

The modified file was added to the staging area and committed to save the changes made in branch-B.

**Commands:**

```bash
git add team.txt
git commit -m "Set project lead to Ravi"
```

#### 9.5 Merging Branch-A into Branch-B

The git merge command was used to merge branch-A into the currently active branch-B. Since both branches modified the same line differently, Git generated a merge conflict.

**Command:**

```bash
git merge branch-A
```

#### 9.6 Checking the Merge Conflict

The git status command was used to identify the file containing the merge conflict and check the repository status.

**Command:**

```bash
git status
```

#### 9.7 Viewing the Conflicting File Content

The cat command was used to display the contents of team.txt and examine the conflict markers inserted by Git.

**Command:**

```bash
cat team.txt
```

<img width="940" height="658" alt="image" src="https://github.com/user-attachments/assets/dce61d1b-7b55-44ed-bf68-b2e5892e254a" />


### 10. Resolving the Merge Conflict Manually

#### 10.1 Opening the Conflicting File

The notepad command was used to open the team.txt file in Notepad to manually resolve the merge conflict.

**Command:**

```bash
notepad team.txt
```

#### 10.2 Updating the File Content

The conflicting content was manually replaced by combining the changes from both branches. The final content was updated as follows:

**Final File Content:**

```text
Team Project

Project Lead: Asha and Ravi (co-leads)

Status: Planning
```

#### 10.3 Verifying the Resolved File

The cat command was used to display the updated contents of team.txt and verify that the conflict was resolved correctly.

**Command:**

```bash
cat team.txt
```

#### 10.4 Checking for Remaining Conflict Markers

The grep command was used to search for Git conflict markers and verify that no unresolved conflict markers remained in the file.

**Command:**

```bash
grep -nE '^(<<<<<<<|=======|>>>>>>>)' team.txt
```

#### 10.5 Staging the Resolved File

The git add command was used to add the resolved team.txt file to the staging area.

**Command:**

```bash
git add team.txt
```

#### 10.6 Verifying Repository Status

The git status command was used to verify that the merge conflict had been resolved and the updated file was ready to be committed.

**Command:**

```bash
git status
```

#### 10.7 Committing the Conflict Resolution

The git commit command was used to save the resolved changes and complete the merge operation.

**Command:**

```bash
git commit -m "Resolve merge conflict in team.txt"
```

<img width="940" height="525" alt="image" src="https://github.com/user-attachments/assets/574afb52-2f8f-44db-ae2f-7498462fc549" />


### 11. Merging the Resolved Branch into Main and Final Verification

#### 11.1 Switching to the Main Branch

After resolving the merge conflict in branch-B, the git switch command was used to return to the main branch.

**Command:**

```bash
git switch main
```

#### 11.2 Merging Branch-B into Main

The git merge command was used to merge the resolved branch-B into the main branch. Git performed a fast-forward merge because the main branch was behind branch-B.

**Command:**

```bash
git merge branch-B
```

#### 11.3 Verifying the Final Team File

The cat command was used to display the contents of team.txt and confirm that the resolved project lead information was successfully integrated into the main branch.

**Command:**

```bash
cat team.txt
```

#### 11.4 Checking the Final Repository Files

The ls command was used to list all the files available in the main branch after completing the merging process.

**Command:**

```bash
ls
```

#### 11.5 Checking the Final Repository Status

The git status command was used to verify that all changes were committed successfully and that the working tree was clean.

**Command:**

```bash
git status
```

#### 11.6 Viewing the Final Git Commit History

Finally, the git log command was used to display the complete commit history in graphical form and verify the branch merging and conflict resolution process.

**Command:**

```bash
git log --oneline --graph --decorate --all
```

<img width="940" height="1066" alt="image" src="https://github.com/user-attachments/assets/7033a073-2814-4634-b06d-0306cc99edb8" />


## 5. RESULT

Successfully performed Git merging operations, including fast-forward and non-fast-forward merging. Created feature branches, integrated changes into the main branch, identified and resolved merge conflicts manually, and verified the final commit history and repository status.

## 6. CONCLUSION

This practical provided a clear understanding of Git merging and conflict resolution. It demonstrated how multiple branches can be maintained independently and their changes integrated into a common branch. It also helped understand the importance of resolving conflicts correctly to maintain consistency in collaborative software development.

## 7. LEARNING OUTCOMES

- Understood the concept of Git merging and the importance of integrating changes from different branches.

- Learned how to perform fast-forward and non-fast-forward merging operations.

- Gained knowledge of Git commit history, parent commits, and common ancestors.

- Learned how to create, manage, and delete feature branches after successful merging.

- Understood how merge conflicts occur when different branches modify the same section of a file.

- Learned how to identify and resolve merge conflicts manually using text editors.

- Gained practical experience in staging, committing, and verifying resolved changes.

- Understood how to maintain a clean repository and verify the final Git commit history.
