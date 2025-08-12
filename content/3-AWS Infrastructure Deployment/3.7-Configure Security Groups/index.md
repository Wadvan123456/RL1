---
title : "Configure Security Groups"
date :  "2025-08-12"
weight : 5
chapter : false
pre : " <b> 3.7 </b> "
---

## 3.7 Configure Security Groups

- **EC2 SG**: Allow inbound SSH from your IP, inbound from Redis SG on port 6379, outbound to S3 VPC Endpoint.
- **Redis SG**: Allow inbound from EC2 SG on port 6379, deny all public inbound.
- **Lambda SG**: Allow outbound to EC2 SG, Redis SG, and S3 Endpoint.

---