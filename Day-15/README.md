
# INTERNSHIP DAILY REPORT

# Day 15 – AWS Identity and Access Management (IAM)

**(STU-00045)**

## 1. Objectives

- To understand AWS Identity and Access Management (IAM) and its importance in cloud security.
- To learn how to create and manage IAM users, groups, and roles.
- To understand IAM policies and different types of permissions.
- To learn the difference between authentication and authorization.
- To understand Multi-Factor Authentication (MFA) and the Principle of Least Privilege.
- To practise creating an IAM user and assigning appropriate permissions.
- To understand how IAM helps protect AWS resources from unauthorized access.

## 2. Concepts Learned

### 1. AWS IAM

AWS Identity and Access Management (IAM) is an AWS service used to manage identities and control access to AWS resources.

- It helps administrators decide who can access AWS services.
- IAM manages users, groups, roles and permission policies.
- It provides centralized access management.
- It helps protect AWS resources from unauthorized access.
- It allows administrators to assign permissions based on user requirements.

### 2. IAM Users

An IAM user represents an individual person or application that needs access to AWS resources.

- Each IAM user has a unique username.
- Users can receive permissions according to their responsibilities.
- IAM users can access the AWS Management Console.
- They can also use programmatic access when required.
- Permissions should be limited to the tasks they need to perform.

### 3. IAM Groups

An IAM group is a collection of IAM users who need similar permissions.

- Administrators can add multiple users to a group.
- Permissions can be assigned to the entire group.
- All group members receive the permissions assigned to that group.
- It reduces the need to assign permissions individually.
- Groups make access management easier in large organizations.

### 4. IAM Roles

An IAM role is an identity that provides a set of permissions to trusted users, applications or AWS services.

- Roles provide temporary security credentials.
- They do not require sharing permanent access keys.
- AWS services can use roles to access other services.
- For example, an EC2 instance can use an IAM role to access an S3 bucket.
- Roles improve security by providing controlled access.

### 5. IAM Policies

IAM policies are permission documents that define which actions are allowed or denied on AWS resources.

- IAM policies are generally written in JSON format.
- They define permissions for users, groups and roles.
- Policies contain statements describing access permissions.
- They specify allowed or denied actions.
- They help administrators control access to AWS resources.

### 6. Types of IAM Policies

AWS IAM provides different types of policies to manage permissions.

**a. AWS Managed Policies:** Created and maintained by AWS.

**b. Customer Managed Policies:** Created and managed by users according to organizational requirements.

**c. Inline Policies:** Directly attached to a specific IAM user, group or role.

These policy types help administrators organize and manage permissions effectively.

### 7. Authentication and Authorization

Authentication and authorization are important concepts in AWS security.

**Authentication:**

- Verifies the identity of a user.
- Checks login credentials.
- Confirms whether the user is genuine.
- Example: Signing in using a username and password.

**Authorization:**

- Determines what an authenticated user can access.
- Controls which actions are allowed.
- Defines permissions for AWS resources.

### 8. IAM Policy Structure

IAM policies are written in JSON format and contain different elements.

- **Version:** Specifies the policy language version.
- **Statement:** Contains the permission rules.
- **Effect:** Defines whether an action is Allow or Deny.
- **Action:** Specifies the AWS operations permitted or denied.
- **Resource:** Identifies the AWS resources covered by the policy.
- **Condition:** Specifies additional conditions for applying permissions.

### 9. Multi-Factor Authentication (MFA)

Multi-Factor Authentication adds an additional verification step during login.

- It provides an extra layer of account protection.
- Users must provide a second verification factor.
- This can include a code from an authenticator application.
- It protects accounts even if passwords are compromised.

### 10. Root User vs IAM User

AWS provides a root user and IAM users for account access.

**Root User:**

- Created when an AWS account is registered.
- Has full access to the AWS account.
- Should be protected carefully.
- Should not be used for everyday activities.

**IAM User:**

- Created by an administrator.
- Receives permissions through policies.
- Used for regular AWS activities.
- Access can be controlled according to responsibilities.

### 11. Advantages and Applications of IAM

IAM provides secure and centralized access management for AWS resources.

- Helps manage users, groups and roles.
- Provides fine-grained permission management.
- Supports Multi-Factor Authentication.
- Controls access to services such as EC2 and S3.
- Helps secure applications and cloud environments.

## 3. Practical Implementation

### Step 1 - Opening IAM Users and Starting User Creation

The AWS Management Console was opened and the IAM service was selected. From the IAM navigation panel, the IAM Users section was opened. The Create User option was selected to begin the process of adding a new IAM user.


<img width="940" height="449" alt="image" src="https://github.com/user-attachments/assets/26e48fa2-6008-4a46-a267-50da2a4ee0f1" />
<img width="940" height="445" alt="image" src="https://github.com/user-attachments/assets/08286335-2351-4d9b-8612-80fdd58fe64a" />


### Step 2 - Entering the IAM Username

In the Specify User Details step, the username `test` was entered in the username field. This name identifies the IAM user within the AWS account. After entering the username, the Next button was selected to continue to the permission settings.

<img width="940" height="445" alt="image" src="https://github.com/user-attachments/assets/09df82be-3e10-4a6e-9929-a74d9dd6310b" />

<img width="940" height="445" alt="image" src="https://github.com/user-attachments/assets/1a08aa39-bbc4-48df-a95e-3484e715c17d" />

### Step 3 - Selecting the Permission Option

In the Set Permissions step, the Attach Policies Directly option was selected. This option allows a managed IAM policy to be attached directly to the new user. The available policies were reviewed before proceeding to the next step.
<img width="940" height="449" alt="image" src="https://github.com/user-attachments/assets/7e003980-1c93-44f2-9109-a9e93d9981f9" />


### Step 4 - Reviewing the User Details

The Review and Create page was used to check the user details before completing the process. The username and selected settings were reviewed to make sure the information was correct. The Create User button was then selected to submit the user creation request.

<img width="940" height="452" alt="image" src="https://github.com/user-attachments/assets/ebe34d56-129b-4213-b5f4-97ac5461eaa3" />


### Step 5 - Verifying Successful User Creation

The AWS IAM console displayed a successful user creation message. The newly created user named `test` was also visible in the IAM Users list. This confirmed that the user creation process had been completed successfully.
<img width="940" height="445" alt="image" src="https://github.com/user-attachments/assets/8801ad5e-15e7-48b3-b8a3-978848722b66" />



### Step 6 - Checking the Attached IAM Policy

The newly created user's details page was opened and the Permissions tab was checked. The permissions list showed the AWS managed policy `AmazonS3ReadOnlyAccess` attached directly to the user. This policy provides read-only permissions for Amazon S3, allowing the user to view permitted S3 resources without granting full administrative access.

<img width="940" height="453" alt="image" src="https://github.com/user-attachments/assets/7380ba4c-454a-4caf-b503-f42de3026ae3" />


## 4. Key Learnings

- Understood the purpose of AWS IAM and how it controls access to AWS resources.
- Learned the functions of IAM users, groups, roles and permission policies.
- Understood the difference between authentication and authorization and the importance of least privilege.
- Learned how MFA adds an extra layer of protection to AWS account sign-in.

## 5. Conclusion

Successfully created an IAM user named `test` in the AWS Management Console. The user creation process was completed and verified in the IAM Users list. The Permissions tab was then checked, and the AWS managed policy `AmazonS3ReadOnlyAccess` was confirmed as directly attached to the user. Through this practical, the process of creating an IAM user, selecting a permission policy and checking the assigned access was understood.
