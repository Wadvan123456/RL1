---
title: "Run Training Loop on EC2"
date: "2025-08-12"
weight: 4.1
chapter: false
pre: " <b> 4.1 </b> "
---
## 4.1 Run Training Loop on EC2

- **Launch an EC2 Instance:**  
  - Go to AWS Console → EC2 → Launch Instance.  
  - Choose an AMI (Ubuntu 20.04 LTS or AWS Deep Learning AMI).  
  - Select instance type (e.g., `g4dn.xlarge` with GPU support).  
  - Configure network: select your VPC and private subnet.  
  - Attach an IAM Role with permissions for S3, ElastiCache, CloudWatch.  
  - Open SSH port only for your IP address.  
  - Launch and connect to the instance via SSH.

- **Deploy Training Scripts:**  
  - Set up Python environment and RL libraries (TensorFlow, PyTorch, redis-py, etc.).  
  - Connect to Redis and S3 to fetch data.  
  - Run the training loop: collect states, update policies, periodically save checkpoints to S3, and log progress.

---
