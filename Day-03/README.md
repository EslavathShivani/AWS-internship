
# INTERNSHIP DAILY REPORT

# DAY 3 – Amazon S3 (Buckets and Objects)

**(STU-00045)**

## 1. Aim

To create an Amazon S3 bucket and understand how to store and manage files, logs, images, videos, and static website files using AWS.

## 2. Technical Concepts and Fundamentals

- **Amazon S3 (Simple Storage Service):** Amazon S3 is an AWS storage service used to store and retrieve data from anywhere through the internet. It is designed for scalable, durable and secure storage.

- **Object-level storage:** S3 stores data as objects rather than as files inside a traditional disk-based file system. An object consists of the data, a key (the object's name), and metadata. Objects are stored inside buckets.

- **Purpose of S3:** S3 can be used to store documents, images, videos, application files, backups, logs and other data. It is useful when applications need scalable storage and convenient access to stored data.

- **Buckets and objects:** A bucket is a container in which objects are stored. An object is an individual item of data uploaded to a bucket. A bucket must be created before objects can be uploaded to it.

- **Global namespace and account-regional namespace:** Bucket names in the global namespace must be unique across the relevant AWS partition. The account-regional namespace scopes bucket-name uniqueness to an AWS account and Region. The practical session included creating buckets using the naming options shown in the console.

- **Write Once, Read Many (WORM):** WORM is a data-protection approach in which stored data can be written and then read, but cannot be changed or deleted during the protected retention period. In Amazon S3, this type of protection is provided through S3 Object Lock when it is configured.

- **Access Control Lists (ACLs):** ACLs are a way to grant access permissions to buckets and objects. During bucket creation, the console also showed the Object Ownership setting. With Bucket owner enforced, ACLs are disabled and access is managed using policies and other supported access controls.

## 3. Practical Implementation

### Step 1 – AWS Management Console and searching for Amazon S3 service

<img width="1900" height="908" alt="day3-1" src="https://github.com/user-attachments/assets/b197304e-2a4a-4d2f-91a5-74a793c374c8" />


### Step 2 - Amazon S3 dashboard and Create Bucket option

<img width="1901" height="915" alt="day3-2" src="https://github.com/user-attachments/assets/2cf7ddb6-f151-418e-b4e3-e85e2826bf38" />


### Step 3 - Bucket type selection, namespace configuration and bucket name entry


<img width="1903" height="913" alt="day3-3" src="https://github.com/user-attachments/assets/19267c02-b5d6-4916-99a5-dc43d3055671" />

### Step 4 - Object Ownership configuration and Block Public Access settings

<img width="1901" height="909" alt="day3-4" src="https://github.com/user-attachments/assets/d4d3f533-adbd-48d0-86ba-1064cc8c4350" />


### Step 5 – Default encryption, server-side encryption and storage class configuration

<img width="1906" height="910" alt="day3-5" src="https://github.com/user-attachments/assets/afd23c70-37ac-4bd6-b6ac-3abcba69c335" />


### Step 6 - Successful creation of the first S3 bucket

<img width="1917" height="912" alt="day3-6" src="https://github.com/user-attachments/assets/eb930c02-2940-4959-bc40-f51f19ccb6ea" />


### Step 7 - Creating the second S3 bucket using Account Regional Namespace

<img width="1901" height="907" alt="day3-7" src="https://github.com/user-attachments/assets/f328db19-9344-4337-8692-c9145c857b87" />



### Step 8 - Successful creation of the second S3 bucket with a custom name

<img width="1920" height="917" alt="day3-8" src="https://github.com/user-attachments/assets/7186f433-5961-4bdb-b726-dc35e7a0b054" />


### Step 9 - Opening the S3 bucket and selecting the Upload option to add an object

<img width="1901" height="912" alt="day3-9" src="https://github.com/user-attachments/assets/f61595fe-33a3-4602-a133-5476284d9be5" />


### Step 10 - Selecting a file from the computer and configuring the upload destination


<img width="1901" height="906" alt="day3-10" src="https://github.com/user-attachments/assets/61d56262-7435-4c77-9b4f-2d3bf424f89a" />

### Step 11 - Successful file upload and upload status confirmation

<img width="1920" height="908" alt="day3-11" src="https://github.com/user-attachments/assets/5892594f-131f-4a40-b8f4-c9fd3c095906" />


### Step 12 - Viewing the uploaded S3 object and checking its properties and details

<img width="1903" height="912" alt="day3-12" src="https://github.com/user-attachments/assets/5aba36f4-e9df-4388-a9b6-3b37e0a6ae02" />


### Step 13 - Accessing the uploaded object's URL through a web browser


<img width="1920" height="330" alt="day3-13" src="https://github.com/user-attachments/assets/17ac1c19-bc69-486d-9c7b-8b78a7970d6d" />


## 4. Result

Successfully understood Amazon S3, object-level storage, buckets, and objects. Learned about bucket naming options, WORM protection, ACLs, and Object Ownership settings.

## 5. Conclusion

This practical provided knowledge of AWS cloud storage and its applications. It helped me understand how Amazon S3 stores and manages data securely, efficiently, and reliably.

## 6. Key Learning Outcomes

- Understood the fundamentals and purpose of Amazon S3 (Simple Storage Service).
- Learned how object-level storage works in AWS.
- Understood the difference between S3 buckets and objects.
- Learned about Global Namespace and Account-Regional Namespace.
- Understood the concept of Write Once, Read Many (WORM).
