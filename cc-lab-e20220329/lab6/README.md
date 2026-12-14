
# Cloud Lab 6 Submission — S3 Events with AWS Lambda

- **Student name:** KAING Sophea
- **Student ID:** e20220329
- **Learner Lab user name:** voclabs/user5619312=KAING_SOPHEA
- **Bucket name:** my-bucket-218957849230
- **Date completed:** 14 December 2026

---

## Files sorted by type

![Uploaded file moved into its type folder](images/01-s3-organized.png)

**Which files did you upload, and which folders did the function create?**

I uploaded a PDF file named `CC-Week1.pdf` to my S3 bucket.

The bucket also contains a folder named `png/`. However, the uploaded PDF file is still visible in the root of the bucket, so the automatic file organization did not complete successfully during my test.

## CloudWatch logs

![CloudWatch log events](images/02-cloudwatch-logs.png)

## Function code

My function code is in [lambda_function.py](lambda_function.py).

---

## Questions

### 1. Describe, step by step, what happens from the moment you click Upload until the log line appears in CloudWatch. Name each AWS service involved.

**Answer:**

1. First, I upload a file to my Amazon S3 bucket.
2. Amazon S3 detects the uploaded file and generates a PUT event.
3. The S3 event notification triggers my AWS Lambda function.
4. AWS Lambda executes the Python code using the permissions provided by the IAM execution role (LabRole).
5. The function reads the bucket name and file key from the event.
6. The function identifies the file extension and attempts to copy the file into its corresponding folder.
7. The function attempts to delete the original file and count the files in each folder.
8. Amazon CloudWatch Logs stores the Lambda execution output and error messages.

**AWS services involved:** Amazon S3, AWS Lambda, AWS IAM, and Amazon CloudWatch.

### 2. Why was the trigger limited to PUT events? What would happen with All object create events?

**Answer:**

The trigger was limited to PUT events because the Lambda function copies uploaded files into folders in the same S3 bucket.

The copy operation also generates an object creation event. If I selected All object create events, the copy operation could trigger the Lambda function again, causing recursive invocations.

Using only PUT events prevents the function's copy operation from triggering itself.

### 3. The function uses LabRole. Which two permissions does this role need for the function to work?

**Answer:**

The LabRole needs two main permissions:

1. **Amazon S3 permissions:** To list, read, copy, and delete objects in the S3 bucket.
2. **Amazon CloudWatch Logs permissions:** To create log streams and write execution logs.

These permissions allow the Lambda function to process files in S3 and send its execution logs to CloudWatch.

### 4. You never started or stopped a server in this lab. Who runs your code, and what do you pay for?

**Answer:**

AWS Lambda runs my code automatically without requiring me to manage or maintain a server.

AWS manages the underlying infrastructure. I pay based on the number of function requests and the compute time used during execution, subject to AWS pricing and the applicable free tier.

## Clean up

- [ Yes ] Lambda function deleted.
- [ Yes ] S3 bucket emptied and deleted.
