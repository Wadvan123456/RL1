---
title : "Create IAM Roles and Policies"
date :  "2025-08-12"
weight : 2
chapter : false
pre : " <b> 3.2 </b> "
---

## 3.2 Create IAM Roles and Policies

1. **Create EC2 Role**
   - Navigate to **IAM** → **Roles** → **Create role**.
   - Select **AWS service** → **EC2**.
   - Attach policies:
     - `AmazonS3FullAccess` (or restrict to your bucket)
     - Custom policy for ElastiCache access (if needed)
     - `CloudWatchAgentServerPolicy` (for logging)
   - Name: `RL-EC2-Role`.
   - Create.

2. **Create Lambda Role**
   - Create a new role for Lambda with:
     - S3 read permissions
     - CloudWatch Logs write permissions
     - VPC access permissions
   - Name: `RL-Lambda-Role`.

---