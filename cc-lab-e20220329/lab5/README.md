
# Cloud Computing – Lab 5: AWS Database Options

## Student Information

- **Student Name:** [KAING Sophea]
- **Student ID:** [e20220329]
- **Course:** Cloud Computing
- **Lab:** Lab 5 – AWS Database Options
- **AWS Region:** US East (N. Virginia) – us-east-1

---

## 1. Introduction

This lab demonstrates how to use different AWS database and storage services to build and run a social media application.

The application uses Amazon EC2 to host the application, Amazon RDS MySQL and Amazon Aurora MySQL for relational database storage, Amazon DynamoDB for post data, and Amazon S3 for image storage.

## 2. AWS Services Used

| AWS Service | Resource Name | Purpose |
|---|---|---|
| Amazon EC2 | aws-database-options-lab-instance | Hosts the application |
| EC2 Security Group | aws-database-options-security-group | Controls inbound and outbound traffic |
| Amazon RDS MySQL | aws-dbo-sql | Stores post information |
| Amazon Aurora MySQL | aws-dbo-aurora | Stores user registration information |
| Amazon DynamoDB | posts | Stores post content |
| Amazon S3 | [Your S3 Bucket Name] | Stores uploaded images |

## 3. Implementation

### 3.1 Create EC2 Security Group

Created a security group named `aws-database-options-security-group` with the required inbound rules:

- SSH – Port 22
- Custom TCP – Port 8000
- Custom TCP – Port 5173

### 3.2 Launch EC2 Instance

Created an Ubuntu EC2 instance named `aws-database-options-lab-instance`.

Installed the required application dependencies, including:

- MySQL Server
- Node.js and npm
- Python and pip
- FastAPI
- Boto3
- MySQL Connector

### 3.3 Create Amazon S3 Bucket

Created an S3 bucket to store images uploaded through the social media application.

### 3.4 Create Amazon RDS MySQL

Created an RDS MySQL database named `aws-dbo-sql` with the initial database name `educative_db`.

Created the `user_post` table to store post IDs and usernames.

### 3.5 Create Amazon Aurora MySQL

Created an Aurora MySQL cluster named `aws-dbo-aurora` with the initial database name `educative_db`.

Created the `users` table to store user email addresses, usernames, and passwords.

### 3.6 Create Amazon DynamoDB Table

Created a DynamoDB table named `posts` with `post_id` as its partition key.

This table stores post titles, content, and image URLs when available.

### 3.7 Configure and Run the Application

Updated `backend.py` with the database endpoints, database credentials, AWS temporary credentials, and S3 bucket name.

Started the application using:

```bash
cd /DatabaseOptions && source venv/bin/activate
cd /DatabaseOptions/socialmedia && npm start
```

Accessed the application through:

```text
http://YOUR_EC2_PUBLIC_IP:5173
```

## 4. Application Features

The social media application demonstrates the following features:

- User registration
- User login
- Creating posts
- Storing post information in databases
- Uploading post images to Amazon S3
- Retrieving post information

## 5. Screenshots

### Screenshot 01 – Security Group

![Security Group](images/01-security-group.png)

### Screenshot 02 – EC2 Instance Running

![EC2 Instance](images/02-ec2-running.png)

### Screenshot 03 – S3 Bucket

![S3 Bucket](images/03-s3-bucket.png)

### Screenshot 04 – RDS MySQL

![RDS MySQL](images/04-rds-sql.png)

### Screenshot 05 – Aurora MySQL Cluster

![Aurora Cluster](images/05-aurora-cluster.png)

### Screenshot 06 – DynamoDB Table

![DynamoDB Table](images/06-dynamodb-table.png)

### Screenshot 07 – Application Started

![Application Started](images/07-app-start.png)

### Screenshot 08 – Application in Browser

![Application Browser](images/08-app-browser.png)

### Screenshot 09 – Final Infrastructure

![Final Infrastructure](images/09-final-infrastructure.png)

### Screenshot 10 – Signup and Sample Post

![Signup and Sample Post](images/10-signup-post.png)

## 6. Conclusion

In this lab, I learned how to create and configure different AWS services, including EC2, RDS MySQL, Aurora MySQL, DynamoDB, and S3.

I also practiced connecting these services to a web application and using different database systems to store user information, post content, and uploaded images.

This lab helped me understand how multiple AWS services can work together to support a web application.
