---
title : "Create and Configure VPC"
date :  "2025-08-12"
weight : 1
chapter : false
pre : " <b> 3.1 </b> "
---

## 3.1 Create and Configure VPC

1. **Access VPC Dashboard**
   - Log in to AWS Management Console.
   - Navigate to **VPC** service.

2. **Create a new VPC**
   - Click **Your VPCs** → **Create VPC**.
   - Enter Name: `RL-VPC`.
   - IPv4 CIDR block: `10.0.0.0/16`.
   - Leave IPv6 CIDR block blank.
   - Enable **DNS hostnames** and **DNS resolution**.
   - Click **Create VPC**.

3. **Create Subnets**
   - Go to **Subnets** → **Create subnet**.
   - Create **Private Subnet 1**:
     - Name: `Private-Subnet-EC2`
     - VPC: `RL-VPC`
     - Availability Zone: choose one (e.g., us-east-1a)
     - IPv4 CIDR block: `10.0.1.0/24`
   - Create **Private Subnet 2**:
     - Name: `Private-Subnet-Redis`
     - VPC: `RL-VPC`
     - Availability Zone: different AZ (e.g., us-east-1b)
     - IPv4 CIDR block: `10.0.2.0/24`
   - Create **Public Subnet**:
     - Name: `Public-Subnet`
     - VPC: `RL-VPC`
     - Availability Zone: choose one
     - IPv4 CIDR block: `10.0.10.0/24`

4. **Internet Gateway (IGW)**
   - Go to **Internet Gateways** → **Create internet gateway**.
   - Name it `RL-IGW`.
   - Attach to `RL-VPC`.

5. **Route Tables**
   - Create a Route Table for the public subnet:
     - Name: `Public-Route-Table`.
     - Add a route for `0.0.0.0/0` to IGW.
     - Associate with `Public-Subnet`.
   - Create a Route Table for private subnets:
     - Name: `Private-Route-Table`.
     - Initially no route to IGW.
     - Associate with `Private-Subnet-EC2` and `Private-Subnet-Redis`.

6. **NAT Gateway** (to allow private subnet instances access Internet)
   - In **Public-Subnet**, create an Elastic IP.
   - Go to **NAT Gateways** → **Create NAT Gateway**, select `Public-Subnet` and the Elastic IP.
   - Update `Private-Route-Table` to add route `0.0.0.0/0` → NAT Gateway.

---