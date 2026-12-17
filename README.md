# Serverless Celebrity Recognition on AWS

A serverless web app that recognises public figures in uploaded photos. Users sign in, upload an image, and get back the names of the people in it with confidence scores. There are no servers to manage: everything runs on managed AWS services.

Built during my cloud computing internship at CloudFruition Ghana (2024).

## Architecture

```mermaid
flowchart LR
    U[User] -->|Sign in| C[Amazon Cognito]
    U -->|Upload image| W[React web app<br/>AWS Amplify]
    W -->|Store in public/| S3[(Amazon S3)]
    S3 -->|Upload event| L[AWS Lambda<br/>Python]
    L -->|RecognizeCelebrities| R[Amazon Rekognition]
    L -->|Save results| D[(Amazon DynamoDB)]
    L -->|Save JSON| S3
    W -->|GraphQL query| A[AWS AppSync]
    A --> D
```

## How it works

1. The user signs in through **Amazon Cognito**.
2. The React app uploads an image to the `public/` folder of an **S3** bucket.
3. The upload triggers a **Lambda** function written in Python.
4. Lambda calls **Amazon Rekognition** (`RecognizeCelebrities`). For each face, it gets the person's name, a confidence score and the face's position.
5. The results are saved as a JSON file in S3 (`results/`) and as items in **DynamoDB**.
6. When the user clicks **Fetch Results**, the app queries **AWS AppSync** (GraphQL), which reads from DynamoDB and shows the results.

## Tech stack

| Layer | Service / tool |
|---|---|
| Frontend | React, AWS Amplify UI |
| Authentication | Amazon Cognito |
| Storage | Amazon S3 |
| Processing | AWS Lambda (Python, boto3) |
| Image recognition | Amazon Rekognition |
| Database | Amazon DynamoDB |
| API | AWS AppSync (GraphQL) |

## Project structure

```
├── src/App.js                   # React UI: sign-in, upload, results
├── src/graphql/                 # GraphQL queries, mutations, subscriptions
├── amplify/Lambda_function.py   # Lambda: Rekognition → S3 + DynamoDB
└── amplify/backend/             # Amplify config: Cognito, S3, AppSync
```

## Run it yourself

**You need:** an AWS account, Node.js 18+, and the Amplify CLI (`npm install -g @aws-amplify/cli`, then `amplify configure`).

1. **Clone and install**
   ```bash
   git clone https://github.com/apcnkye7/Gabby_Image_Recognition_with_AWS-Js.git
   cd Gabby_Image_Recognition_with_AWS-Js
   npm install
   ```
2. **Deploy the Amplify backend** (Cognito, S3, AppSync). This also generates `src/aws-exports.js`.
   ```bash
   amplify init
   amplify push
   ```
3. **Create the DynamoDB table** `CelebrityImageMetdata` with partition key `ImageKey` (String) and sort key `Timestamp` (String). In AppSync, set this table as the API's data source.
4. **Create the Lambda function** (Python) from `amplify/Lambda_function.py`. Give its role permission for `rekognition:RecognizeCelebrities`, `s3:GetObject`, `s3:PutObject` and `dynamodb:PutItem`.
5. **Add the S3 trigger** on the bucket: all object-create events, with prefix `public/`. The prefix matters: Lambda writes its results to `results/`, so limiting the trigger to `public/` stops the function from triggering itself.
6. **Start the app**
   ```bash
   npm start
   ```
   Open http://localhost:3000, sign up, upload a photo and click **Fetch Results**.

**Clean up** to avoid charges: `amplify delete`, then delete the Lambda function and the DynamoDB table.

## Results

![Results screen](docs/results.png)

In testing, Rekognition returned confidence scores above 90% for most images.

## What I learned

- Designing an event-driven serverless pipeline (S3 → Lambda → Rekognition)
- Granting IAM permissions so each service can access only what it needs
- Serving data through a GraphQL API with AWS AppSync
- Adding user sign-up and sign-in with Amazon Cognito

## Possible improvements

- Handle `.png` and `.jpg` filenames in the result key (only `.jpeg` is stripped now)
- Show live results with AppSync subscriptions (already generated in `src/graphql/subscriptions.js`)
- Display a thumbnail of the uploaded image next to its results

## Author

**Hammond Gabriel Kotei** ·
