# AWS Serverless File Sharing System – Secure Upload & Download with S3 + Lambda + API Gateway

A secure, scalable file sharing system built with AWS serverless architecture using S3, Lambda, API Gateway, and IAM.

## 📁 Project Structure

```
serverless-file-sharing/
├── README.md
├── download.py          # Lambda function for file downloads
├── upload.py            # Lambda function for file uploads
├── inline.json          # IAM policy for S3 access
└── screenshots/         # Project demonstration images
    ├── ProjectArchitecture.png
    ├── postman-test.png
    ├── curl-upload.png
    ├── curl-download.png
    ├── s3-bucket-view.png
    ├── s3-file-details.png
    └── base64-response.png
```

## 🚀 Overview

This serverless file sharing system allows users to:

- Upload files securely to Amazon S3 via REST API
- Download files through authenticated endpoints
- Scale automatically without server management
- Pay only for usage with no idle costs

## Project Architecture

![Project Architecture](./screenshots/ProjectArchitecture.png)

## 🏗️ Architecture Components

| Service         | Purpose        | Function                           |
| --------------- | -------------- | ---------------------------------- |
| **Amazon S3**   | File Storage   | Stores uploaded files securely     |
| **AWS Lambda**  | Compute        | Processes upload/download requests |
| **API Gateway** | API Management | Provides RESTful endpoints         |
| **IAM**         | Security       | Controls access permissions        |

## 🔧 AWS Console Setup Guide

### Step 1: Create S3 Bucket

1. Go to **AWS Console** → **S3**
2. Click **"Create bucket"**
3. **Bucket name**: `my-file-sharing-bucket-01`
4. **Region**: us-east-1 (or your preferred region)
5. Keep **"Block all public access"** enabled
6. Click **"Create bucket"**

### Step 2: Create IAM Role

1. Go to **AWS Console** → **IAM** → **Roles**
2. Click **"Create role"**
3. **Trusted entity**: AWS service → Lambda
4. **Permissions**: Attach `AWSLambdaBasicExecutionRole`
5. **Role name**: `lambdaFileSharingRole`
6. Click **"Create role"**

7. **Add S3 permissions**:
   - Open the created role
   - **Add permissions** → **Create inline policy**
   - Use **JSON** tab and paste content from `inline.json`
   - **Policy name**: `S3FileSharingPolicy`
   - Click **"Create policy"**

### Step 3: Deploy Lambda Functions

#### Upload Function

1. Go to **AWS Console** → **Lambda**
2. Click **"Create function"**
3. **Function name**: `UploadFunction`
4. **Runtime**: Python 3.9
5. **Execution role**: Use existing → `lambdaFileSharingRole`
6. Copy code from `upload.py` into the function
7. Click **"Deploy"**

#### Download Function

1. Click **"Create function"**
2. **Function name**: `DownloadFunction`
3. **Runtime**: Python 3.9
4. **Execution role**: Use existing → `lambdaFileSharingRole` //use your Iam Role that you are created//
5. Copy code from `download.py` into the function
6. Click **"Deploy"**

### Step 4: Configure API Gateway

1. Go to **AWS Console** → **API Gateway**
2. Click **"Create API"** → **REST API** → **Build**
3. **API name**: `FileSharingAPI`
4. Click **"Create API"**

5. **Create /files resource**:

   - **Actions** → **Create Resource**
   - **Resource Name**: `files`
   - **Resource Path**: `/files`
   - Enable **CORS**
   - Click **"Create Resource"**

6. **Add POST method**:

   - Select `/files` resource
   - **Actions** → **Create Method** → **POST**
   - **Integration type**: Lambda Function
   - Enable **"Use Lambda Proxy integration"**
   - **Lambda Function**: `UploadFunction`
   - Click **"Save"**

7. **Add GET method**:

   - **Actions** → **Create Method** → **GET**
   - **Integration type**: Lambda Function
   - Enable **"Use Lambda Proxy integration"**
   - **Lambda Function**: `DownloadFunction`
   - Click **"Save"**

8. **Deploy API**:
   - **Actions** → **Deploy API**
   - **Deployment stage**: [New Stage] → `dev`
   - Click **"Deploy"**
   - **Copy the Invoke URL** for testing

## 🧪 Testing the System

### Upload File

```bash
curl -X POST "https://your-api-id.execute-api.us-east-1.amazonaws.com/dev/files?fileName=test.txt" \
     -H "Content-Type: text/plain" \
     --data "Hello From Vadla Vamsi Krishna !!"
```

**Expected Response**:

```json
{ "statusCode": 200, "body": "File uploaded successfully!" }
```

### Download File

```bash
curl "https://your-api-id.execute-api.us-east-1.amazonaws.com/dev/files?fileName=test.txt"
```

**Expected Response**: Base64 encoded file content

## 📸 Project Demonstration

### Postman Testing

![Postman Test](./screenshots/postman-test.png)
_API testing interface showing successful file upload_

### Command Line Upload

![Upload Success](./screenshots/curl-upload.png)
_Terminal showing successful file upload with status code 200_

### Command Line Download

![Download Test](./screenshots/curl-download.png)
_Terminal showing file download and content verification_

### S3 Bucket Verification

![S3 Bucket](./screenshots/s3-bucket-view.png)
_AWS S3 console showing uploaded file in bucket_

### File Details in S3

![S3 File Details](./screenshots/s3-file-details.png)
_S3 object properties and metadata view_

### Base64 Content Verification

![Base64 Decoder](./screenshots/base64-response.png)
_Decoding API response to verify file content_

## 🔐 Security Features

- IAM Role-based Access - Lambda functions have minimal required permissions
- S3 Bucket Security - Private bucket with controlled access
- API Gateway Integration - Secure API endpoints with AWS authentication
- No Public Access - Files accessible only through authenticated API calls

## 🎯 Learning Outcomes

This project demonstrates proficiency in:

- AWS Lambda - Writing serverless functions in Python
- Amazon S3 - Secure file storage and retrieval
- API Gateway - RESTful API design and deployment
- IAM Security - Implementing least-privilege access policies
- Integration - Connecting multiple AWS services seamlessly
- Testing - API validation using Postman and cURL

## 🔗 Useful Resources

- [AWS Lambda Documentation](https://docs.aws.amazon.com/lambda/)
- [Amazon S3 Developer Guide](https://docs.aws.amazon.com/s3/)
- [API Gateway REST API Reference](https://docs.aws.amazon.com/apigateway/)
- [IAM Best Practices](https://docs.aws.amazon.com/IAM/latest/UserGuide/best-practices.html)

---

**Technology Stack**: AWS Lambda, S3, API Gateway, IAM, Python  
**Architecture**: Serverless, Event-driven, RESTful API

**Project Author**: Vadla Vamsi Krishna

🔗 GitHub: [github.com/vadla-vamsikrishna](https://github.com/vadla-vamsikrishna)

🔗 LinkedIn: [linkedin.com/in/vadla-vamsi-krishna-4771172ab/)

🙏 Credits

Inspired by a YouTube tutorial "Tech With Yeshwanth" but implemented in my own way:

✍ Wrote custom IAM policies

🛠 Debugged independently

☁️ Deployed a fully working AWS solution
