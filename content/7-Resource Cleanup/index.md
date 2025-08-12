---
title : "Resource Cleanup"
date : "2025-08-12"
weight : 7
chapter : false
pre : " <b> 7. </b> "
---

## 7. Resource Cleanup

Properly cleaning up AWS resources after completing your Reinforcement Learning project is essential to avoid unnecessary charges and maintain a tidy cloud environment.

---

### 7.1 Terminate EC2 Instances

- Navigate to the **EC2 Dashboard** in AWS Console.
- Select the instances used for training and inference.
- Stop or terminate instances to release compute resources.
- Verify that the instance state changes to `terminated`.

---

### 7.2 Delete ElastiCache Redis Clusters

- Go to **ElastiCache Dashboard**.
- Select your Redis clusters.
- Choose **Delete** to remove clusters and associated endpoints.
- Confirm deletion to avoid ongoing charges.

---

### 7.3 Clean Up S3 Buckets and Data

- Open the **S3 Console**.
- Identify buckets storing datasets, checkpoints, and logs.
- Delete unnecessary files or entire buckets if no longer needed.
- Empty the bucket before deletion to avoid errors.

---

### 7.4 Remove Unused VPC Endpoints, Security Groups, and Network ACLs

- Visit the **VPC Console**.
- Review VPC Endpoints and remove those no longer in use.
- Delete security groups not associated with any resource.
- Clean up network ACLs that are unused.

---

### 7.5 Delete IAM Roles and Policies

- Access the **IAM Console**.
- Detach policies from roles that are no longer required.
- Delete custom IAM roles and policies created for the RL system.

---

### 7.6 Verify Billing Dashboard

- Check the **AWS Billing Dashboard** to ensure no unexpected charges.
- Set up billing alerts for future projects to monitor cost usage.

---


