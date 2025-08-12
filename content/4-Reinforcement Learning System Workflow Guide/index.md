---
title : "Reinforcement Learning System Workflow"
date :  "2025-08-12"
weight : 4
chapter : false
pre : " <b> 4. </b> "
---

## Reinforcement Learning System Workflow on AWS

In this section, you will learn how to:  
- Execute training loops on Amazon EC2 instances for scalable RL model training  
- Enable fast and reliable communication between EC2 and Amazon ElastiCache (Redis) for state sharing and experience replay  
- Store and retrieve large datasets, checkpoints, and logs using Amazon S3  
- Automate evaluation and inference workflows via AWS Lambda triggered by S3 events or API Gateway requests  

### Steps

1. [Run Training Loop on EC2](./4.1-training-ec2/)  
2. [Configure EC2 to Redis Communication](./4.2-ec2-redis-communication/)  
3. [Manage Data Storage with S3](./4.3-manage-s3-data/)  
4. [Set Up Lambda Triggers and API Gateway](./4.4-lambda-apigateway/)  
