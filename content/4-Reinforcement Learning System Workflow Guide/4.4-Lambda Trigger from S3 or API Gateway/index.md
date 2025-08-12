---
title: "Lambda Trigger from S3 or API Gateway"
date: "2025-08-12"
weight: 4.4
chapter: false
pre: " <b> 4.4 </b> "
---
## 4.4 Lambda Trigger from S3 or API Gateway

- **Create Lambda Function:**  
  - AWS Console → Lambda → Create function.  
  - Choose Python or Node.js runtime.  
  - Attach IAM Role with read access to S3 and write access to CloudWatch Logs.

- **Configure Triggers:**  
  - **S3 Trigger:**  
    Set the Lambda to trigger on `ObjectCreated` events in your S3 bucket (e.g., when a new checkpoint is uploaded).  
  - **API Gateway Trigger:**  
    Create REST API → Define resources and methods → Integrate with Lambda for inference or model management.

- **Lambda Function Use Cases:**  
  - Automatically evaluate new model checkpoints.  
  - Send notifications or update dashboards.  
  - Perform inference when triggered by API requests.

---