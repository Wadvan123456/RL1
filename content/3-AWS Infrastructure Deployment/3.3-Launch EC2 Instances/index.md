---
title : "Launch EC2 Instances"
date :  "2025-08-12"
weight : 3
chapter : false
pre : " <b> 3.3 </b> "
---

### 3.3 Launch EC2 Instances

1. **Launch Instance**
   - Go to **EC2 Dashboard** → **Launch Instance**.
   - Select an AMI (Ubuntu 20.04 LTS recommended).
   - Choose instance type (e.g., `g4dn.xlarge` for GPU).
   - Configure instance details:
     - Network: `RL-VPC`
     - Subnet: `Private-Subnet-EC2`
     - Auto-assign Public IP: **Disable**
     - Attach IAM role: `RL-EC2-Role`
   - Add storage as needed.
   - Configure security group to allow:
     - Inbound SSH from your IP.
     - Inbound from Redis SG on required port (default 6379).
   - Review and launch.

2. **Connect to EC2**
   - Use SSH with your key pair.

---