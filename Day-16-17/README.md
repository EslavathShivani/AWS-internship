
# INTERNSHIP DAILY REPORT

# Day 16 & Day 17 – AWS IAM User Management, AWS CLI and Amazon S3 Permissions

**(STU-00045)**

## 1. OBJECTIVES

- To understand AWS Identity and Access Management (IAM) and its role in controlling access to AWS resources.
- To learn about IAM users, roles, trust policies and permission policies.
- To understand AWS STS and temporary security credentials.
- To practise role assumption using sts:AssumeRole.
- To perform AWS operations using AWS CLI.
- To create an S3 bucket, manage access permissions and upload files.

## 2. Concepts Learned

### 1. Introduction to AWS IAM

AWS IAM stands for Identity and Access Management. It helps us manage users and control who can access AWS services. Using IAM, we can decide what actions a user is allowed to perform.

### 2. IAM Users and Permissions

An IAM user is created for a person or application that needs to access AWS. We can assign permissions to each user based on their work. This helps prevent users from accessing services they do not need.

### 3. IAM Roles

An IAM role provides temporary permissions to a user or service. An authorized user or service can assume a role and use its permissions for a limited time.

### 4. Trust Policies

A trust policy tells AWS who is allowed to assume a particular IAM role. It defines which users or services can use that role.

### 5. Permission Policies

Permission policies define what actions a user or role can perform. They can allow or deny actions such as reading, uploading or deleting files in an S3 bucket.

### 6. AWS Security Token Service (STS)

AWS STS generates temporary security credentials. When a user successfully assumes a role, STS provides temporary credentials, including an access key, secret access key and session token. These credentials expire after a specific time.

### 7. sts:AssumeRole

The sts:AssumeRole action allows an authorized user or service to request temporary access to an IAM role. The user must have the required permission, and the role must trust that user.

### 8. Same-Account Role Assumption

Same-account role assumption means a user can assume a role within the same AWS account. The user's permissions and the role's trust policy work together to allow access.

### 9. AWS CLI

AWS CLI stands for AWS Command Line Interface. It allows us to work with AWS services using commands in a terminal instead of performing every operation through the AWS Console.

### 10. Amazon S3 Buckets and Objects

Amazon S3 is a storage service provided by AWS. It stores data in the form of objects inside buckets. We can upload, download and manage files using the AWS Console or AWS CLI.

### 11. S3 Object Ownership and Public Access Settings

S3 ownership settings help manage who owns the objects stored in a bucket. Public access settings help control whether people outside the AWS account can access the bucket or its objects.

### 12. Access Control Lists (ACLs)

ACL stands for Access Control List. It is used to provide permissions to AWS accounts or predefined groups. For example, a public-read ACL allows everyone to read the permitted bucket or object when public access is enabled.

### 13. Same-account AssumeRole Flow

```text
IAM User
    |
    | User policy allows sts:AssumeRole on target role
    |
    v
AWS STS <---- Role trust policy trusts the IAM user
    |
    | Returns temporary credentials
    |
    v
Assumed Role Session
    |
    | Uses permissions attached to the role
    |
    v
Allowed AWS Resources
```

## 3. Practical Implementation

### Step 1 – Installing AWS CLI

First, we explored the AWS CLI installation page and learned how to install AWS CLI on a Windows system.

<img width="940" height="450" alt="image" src="https://github.com/user-attachments/assets/26f2775d-685f-4905-a590-2d71f88711a3" />


### Step 2 - Opening IAM Users

We opened the AWS Management Console, searched for IAM and selected the Users section. Then we clicked on Create user to start creating a new IAM user.

<img width="940" height="445" alt="image" src="https://github.com/user-attachments/assets/f62a37f7-f4f2-4754-9027-31e8fa228735" />


### Step 3 - Entering the IAM Username

We entered DEV as the username. This name is used to identify the IAM user in our AWS account.

<img width="940" height="444" alt="image" src="https://github.com/user-attachments/assets/f0bb1f99-3587-4255-9321-a8cc59be6ebe" />


### Step 4 - Selecting Permissions

In this step, we selected Attach policies directly and chose the required permission policy for the user.

<img width="940" height="445" alt="image" src="https://github.com/user-attachments/assets/4334461e-52b9-461b-aecb-2479ca880578" />


### Step 5 - Reviewing and Creating the IAM User

Before creating the user, we checked the entered username and selected permissions. After reviewing the details, we clicked Create user.

<img width="940" height="449" alt="image" src="https://github.com/user-attachments/assets/44425034-937d-40ed-984e-191d9235cb19" />


### Step 6 - Verifying User Creation

The AWS Console displayed a success message, and the newly created IAM user was visible in the Users list. This confirmed that the user was created successfully.
<img width="940" height="444" alt="image" src="https://github.com/user-attachments/assets/10502364-2853-43db-885d-82c83a2a62be" />



### Step 7 - Creating an Access Key

Next, we opened the Security credentials section of the IAM user and started the process of creating an access key for AWS CLI.

<img width="940" height="450" alt="image" src="https://github.com/user-attachments/assets/1c5fb27c-317f-4cb5-8301-42dcacfce9f8" />


### Step 8 - Selecting Access Key Use Case

We selected the appropriate use case for using the access key through the AWS Command Line Interface.

<img width="940" height="450" alt="image" src="https://github.com/user-attachments/assets/fc66685e-7f56-40e4-829e-1b7afd1ef78c" />


### Step 9 - Adding Access Key Description

We entered a description for the access key so that we could identify its purpose later.

<img width="940" height="444" alt="image" src="https://github.com/user-attachments/assets/47fd3487-bcd8-4b02-9f71-e73d4f02ccec" />


### Step 10 - Retrieving the Access Key

After completing the steps, AWS generated the access key credentials. We learned that the secret access key is displayed only once, so it must be saved securely.

<img width="940" height="444" alt="image" src="https://github.com/user-attachments/assets/ee2417e3-327e-4654-a930-18d6cec1a319" />


### Step 11 - Configuring AWS CLI

We opened Git Bash and used the following command to configure AWS CLI.

**Command:**

```bash
aws configure
```

It asked us to enter the access key, secret access key, default region and output format.

<img width="940" height="144" alt="image" src="https://github.com/user-attachments/assets/2193400e-e068-4de3-a511-d8ca85c8e533" />


### Step 12 - Verifying AWS Identity

After configuration, we used this command to check which AWS identity was connected to our CLI.

**Command:**

```bash
aws sts get-caller-identity
```

It displayed the account ID and ARN of the active IAM user.

<img width="689" height="176" alt="image" src="https://github.com/user-attachments/assets/0422a236-9dab-467c-84de-80f3a388d83c" />


### Step 13 - Opening Amazon S3

Next, we opened the Amazon S3 service in the AWS Console and selected Create bucket to create a new storage bucket.

<img width="940" height="393" alt="image" src="https://github.com/user-attachments/assets/ae1b382a-f0c1-45e1-950c-a36e1b06fb2f" />
<img width="940" height="403" alt="image" src="https://github.com/user-attachments/assets/6c6c1d99-b4f5-462c-84b4-80eb919f445a" />
<img width="940" height="401" alt="image" src="https://github.com/user-attachments/assets/bf5e6742-5f68-426b-8a66-eea0b65222f7" />
<img width="940" height="443" alt="image" src="https://github.com/user-attachments/assets/823602ee-ba82-40ce-87ef-8587d62f20ad" />

### Step 14 - Creating an S3 Bucket Using AWS CLI

We created an S3 bucket using the following command. We specified the Sydney region, ap-southeast-2.

**Command:**

```bash
aws s3api create-bucket --bucket s3-demo-bucket-26-12 --us-east-1 --create-bucket-configuration LocationConstraint=ap-southeast-2
```


<img width="940" height="339" alt="image" src="https://github.com/user-attachments/assets/c749a406-33b4-48bf-a63d-3d19c829e2d8" />

### Step 15 - View and Change Bucket Ownership Controls

**1. View the current ownership controls:**

```bash
aws s3api get-bucket-ownership-controls --bucket s3-demo-bucket-25-12
```

**2. Set Object Writer ownership:**

```bash
aws s3api put-bucket-ownership-controls \
--bucket s3-demo-bucket-25-12 \
--ownership-controls 'Rules=[{ObjectOwnership=ObjectWriter}]'
```

<img width="940" height="211" alt="image" src="https://github.com/user-attachments/assets/dc350887-425b-469a-933a-627d03207d1a" />


### Step 16 – Upload and Manage Objects in an S3 Bucket

This will cover uploading files, checking object permissions, and verifying uploaded objects.

<img width="940" height="445" alt="image" src="https://github.com/user-attachments/assets/713cd98d-df84-4498-bc0e-510de9ad959f" />

<img width="940" height="451" alt="image" src="https://github.com/user-attachments/assets/4e1095be-d348-4faa-a855-8617b8a51e65" />
<img width="940" height="452" alt="image" src="https://github.com/user-attachments/assets/88391cb4-ab59-4404-a36e-8e08b4db4fe5" />
<img width="940" height="446" alt="image" src="https://github.com/user-attachments/assets/600c074e-e7ac-4fb5-9351-615fb5898d26" />
<img width="940" height="485" alt="image" src="https://github.com/user-attachments/assets/b7baa10e-8270-4d23-a90f-697e337570ce" />
<img width="940" height="446" alt="image" src="https://github.com/user-attachments/assets/082cfa53-ef2b-4040-ae2b-7d2f63e8956e" />
<img width="940" height="449" alt="image" src="https://github.com/user-attachments/assets/369aab16-fd8f-475d-9acd-ab8456486ef8" />
<img width="940" height="499" alt="image" src="https://github.com/user-attachments/assets/9c21d7fa-e899-4da2-b7b4-066aa52365e1" />

### Step 17 - AWS S3 Bucket Ownership, Public Access Configuration and ACL Management

**1. Check bucket ownership controls:**

```bash
aws s3api get-bucket-ownership-controls --bucket shivani-s3-demo-408970286894-2026
```

**2. Check public access block:**

```bash
aws s3api get-public-access-block --bucket shivani-s3-demo-408970286894-2026
```

**3. Check bucket ACL:**

```bash
aws s3api get-bucket-acl --bucket shivani-s3-demo-408970286894-2026
```

**4. Set bucket ACL to public-read:**

```bash
aws s3api put-bucket-acl --bucket shivani-s3-demo-408970286894-2026 --acl public-read
```

**5. Verify bucket ACL:**

```bash
aws s3api get-bucket-acl --bucket shivani-s3-demo-408970286894-2026
```

<img width="940" height="734" alt="image" src="https://github.com/user-attachments/assets/9e1b27b5-dab5-4098-8a6c-2faf47dc223d" />
<img width="940" height="436" alt="image" src="https://github.com/user-attachments/assets/48f6ce16-9677-4d49-8084-0d08daa2de46" />


### Step 18 - S3 Object Upload and Object-Level ACL Permission Management

**1. Upload image to S3:**

```bash
aws s3 cp ~/Downloads/BTS.jpg s3://shivani-s3-demo-408970286894-2026/
```

**2. Check object ACL:**

```bash
aws s3api get-object-acl --bucket shivani-s3-demo-408970286894-2026 --key BTS.jpg
```

**3. Grant public-read permission:**

```bash
aws s3api put-object-acl --bucket shivani-s3-demo-408970286894-2026 --key BTS.jpg --acl public-read
```

**4. Verify object ACL:**

```bash
aws s3api get-object-acl --bucket shivani-s3-demo-408970286894-2026 --key BTS.jpg
```

<img width="940" height="871" alt="image" src="https://github.com/user-attachments/assets/8b16c66e-461b-46ee-82fa-04573d8ed104" />

<img width="940" height="446" alt="image" src="https://github.com/user-attachments/assets/b5906a1d-7843-4e81-9f31-87395bcedbc9" />

### Step 19 - S3 Bucket Synchronization and Bucket Management

**1. Check object ACL permissions:**

```bash
aws s3api get-object-acl --bucket shivani-s3-demo-408970286894-2026 --key images.jpeg
```

**2. Synchronize local files with the S3 bucket:**

```bash
aws s3 sync . s3://shivani-s3-demo-408970286894-2026
```

**3. Delete all objects and the bucket:**

```bash
aws s3 rb s3://shivani-s3-demo-408970286894-2026 --force
```

**4. Verify available S3 buckets:**

```bash
aws s3 ls
```
<img width="940" height="737" alt="image" src="https://github.com/user-attachments/assets/35979ca7-cf2c-476f-8b0b-c7dcd9550922" />

<img width="940" height="445" alt="image" src="https://github.com/user-attachments/assets/2af8ab12-5971-4f1a-8d23-0c076dcda9cc" />


## 4. Key Learnings

- Learned to configure AWS S3 bucket ownership controls.
- Understood S3 Block Public Access settings.
- Learned to check and manage bucket-level and object-level ACL permissions.
- Practised uploading files to S3 using AWS CLI.
- Learned to grant and verify public-read permissions for test objects.
- Understood how to synchronize local files with an S3 bucket using aws s3 sync.
- Learned to list and verify S3 buckets using AWS CLI.
- Understood bucket cleanup and deletion operations.

## 5. Conclusion

In this practical session, I learned how to manage AWS S3 buckets using AWS CLI. I practised configuring bucket ownership controls, managing public access settings, checking and modifying ACL permissions, uploading objects, synchronizing files between local storage and S3, and verifying bucket configurations. This session helped me understand S3 storage management and access control.
