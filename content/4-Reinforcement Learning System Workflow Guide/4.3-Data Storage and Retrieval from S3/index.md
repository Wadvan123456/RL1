---
title: "Data Storage and Retrieval from S3"
date: "2025-08-12"
weight: 4.3
chapter: false
pre: " <b> 4.3 </b> "
---

## 4.3 Data Storage and Retrieval from S3

- **Create an S3 Bucket:**  
  - AWS Console → S3 → Create bucket.  
  - Choose a unique name and region.  
  - Block public access and configure bucket policies via IAM Roles.

- **On EC2:**  
  - Install AWS CLI or use SDK (boto3).  
  - Use attached IAM Role for permission-less access to S3.  
  - Upload/download training data, checkpoints, and logs.  
  - Example AWS CLI commands:  
    ```bash
    aws s3 cp checkpoint.pth s3://your-bucket/checkpoints/
    aws s3 cp s3://your-bucket/datasets/data.zip ./data.zip
    ```

---