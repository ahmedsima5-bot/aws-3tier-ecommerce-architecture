# AWS 3-Tier E-Commerce Architecture (SAA-C03 Portfolio Project)

A secure, cost-effective 3-tier e-commerce infrastructure built on **AWS (`us-east-1`)** aligned with **SAA-C03** and Well-Architected best practices within the **AWS Free Tier**.

## Architecture Overview

- **Edge & Presentation Tier:** Amazon CloudFront + S3 (`ecommerce-assets-ahmedsima-2026` with OAC) and an Internet-facing Application Load Balancer (`ecommerce-alb`) across 2 Availability Zones in VPC `vpc-029417c187c60dd2f`.
- **Application Tier:** Amazon EC2 (`ecommerce-app-server-1`, `t3.micro`, Amazon Linux 2023) placed in a private subnet (`10.0.166.122`), with no public IP.
- **Database Tier:** Amazon RDS for MySQL (`ecommerce-db`, `db.t4g.micro`, Single-AZ) isolated in private subnets (`us-east-1a`) with public access disabled.

## Security & Private Connectivity

- **Least-Privilege Security Groups:** Traffic chained across tiers (`ALB-SG` -> `App-SG` -> `DB-SG` on port `3306`).
- **Private Access via VPC Endpoints:** Used **EC2 Instance Connect Endpoint** (`eice-0d37d0988fe92597a`) for secure administrative access to the private EC2 instance without a NAT Gateway or public IP, alongside `ecommerce-vpc-vpce-s3` for S3 traffic.

## Verification & Screenshots

1. **Private EC2-to-RDS Connectivity (Port 3306):**
   - Command: `timeout 5 bash -c '</dev/tcp/ecommerce-db.ciroisyq00ow.us-east-1.rds.amazonaws.com/3306 && echo "Connected to RDS port 3306"'`
   - Output: `Connected to RDS port 3306`
   ![EC2 to RDS Connectivity](./01-ec2-to-rds.png)

2. **EC2 Instance Connect Endpoint (`Available`):**
   ![VPC Endpoints](./02-endpoints.png)

3. **Amazon RDS MySQL Instance (`Available`):**
   ![RDS Database](./03-rds.png)

4. **Application Load Balancer (`Active`):**
   ![Application Load Balancer](./04-alb.png)

## Cost Optimization

Built using Free Tier-eligible resources (`t3.micro`, `db.t4g.micro` Single-AZ, VPC Endpoints) and cleaned up after verification to avoid ongoing charges.
