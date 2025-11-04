# 📁 Lambda File Upload Tutorial
A simple AWS Lambda project that allows users to upload files along with a name and caption. Files are stored in S3, and metadata is saved in DynamoDB. The app provides a stylish HTML form for uploads and a success page.

## Step 1: Setup AWS Resources

#### Architecture Diagram

![](./Images/Architecture%20diagram%20lambda.png)


1. Create an S3 bucket (`dynmolambda`).
2. Create DynamoDB table (`reels`) with primary key `id`.
3. Create IAM role for Lambda and attach permissions for S3 + DynamoDB.
![](./Images/Screenshot%20(236).png)

## Step 2: Deploy Lambda Function
![](./Images/Screenshot%20(237).png)

- Copy the Python code into Lambda console.
- Set environment variables:
  - `BUCKET_NAME = dynmolambda`
  - `TABLE_NAME = reels`
- Assign the IAM role.

## Step 3: Connect API Gateway
![](./Images/Screenshot%20(239).png)

- Create HTTP API.
- Integrate Lambda function.
- Deploy the API and get endpoint URL.


## Step 4: Test File Upload

![](./Images/Screenshot%20(224).png)

- Open API Gateway endpoint in browser.
- Fill Name, Caption, choose File.
- Click Upload.
- Check S3 bucket and DynamoDB table.

## Step 5: Success Page

![](./Images/Screenshot%20(223).png)

- Stylish confirmation page displays Name, Caption, and File URL.

  ## 🧭 Conclusion

This project demonstrates the power of AWS Serverless Architecture by combining multiple services — Lambda, S3, DynamoDB, and API Gateway — to build a scalable and cost-efficient file upload system.

Through this hands-on project, you learn how to:

Integrate AWS services without managing servers

Handle user data securely with IAM and DynamoDB

Store and retrieve files from S3 efficiently

Build API-driven workflows using Lambda functions

This tutorial provides a solid foundation for serverless web applications, event-driven architecture, and AWS-based automation. 🚀


