---
title : "Setup ElastiCache Redis Cluster"
date :  "2025-08-12"
weight : 4
chapter : false
pre : " <b> 3.4 </b> "
---

## 3.4 Setup ElastiCache Redis Cluster

1. Navigate to **ElastiCache** → **Redis** → **Create**.
2. Choose **Cluster Mode Disabled** (single shard) or Enabled (for scale).
3. Select VPC: `RL-VPC`.
4. Choose Subnet Group containing private subnets (`Private-Subnet-Redis`).
5. Create a Security Group allowing inbound on port 6379 only from `Private-Subnet-EC2` Security Group.
6. Launch cluster.

---
