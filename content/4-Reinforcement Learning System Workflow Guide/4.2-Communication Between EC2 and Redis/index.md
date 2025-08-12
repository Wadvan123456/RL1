---
title: "Configure EC2 to Redis Communication"
date: "2025-08-12"
weight: 4.2
chapter: false
pre: " <b> 4.2 </b> "
---

## 4.2 Configure EC2 to Redis Communication

- **Create Redis Cluster (ElastiCache):**  
  - AWS Console → ElastiCache → Create → Redis.  
  - Choose the same VPC and subnet group as your EC2 instances.  
  - Create a Security Group for Redis that allows inbound traffic on port 6379 from your EC2 Security Group.

- **Configure Security Groups:**  
  - Allow outbound traffic from EC2 Security Group to Redis on port 6379.  
  - Allow inbound traffic on Redis Security Group from EC2 Security Group.

- **On EC2:**  
  - Use Redis client libraries (e.g., Python’s `redis-py`) to connect to Redis endpoint.  
  - Push/pull experience replay buffers and synchronize agent states.

---