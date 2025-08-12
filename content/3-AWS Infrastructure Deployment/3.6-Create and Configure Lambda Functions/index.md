---
title : "Create and Configure Lambda Functions"
date :  "2025-08-12"
weight : 5
chapter : false
pre : " <b> 3.6 </b> "
---

## 3.6 Create and Configure Lambda Functions

1. Go to **Lambda** → **Create function**.
2. Choose **Author from scratch**.
3. Runtime: Python 3.x or Node.js.
4. Set VPC to `RL-VPC` with subnets in private range.
5. Attach `RL-Lambda-Role`.
6. Add triggers from S3 or API Gateway.
7. Write code to handle events (e.g., inference requests or post-training tasks).

---