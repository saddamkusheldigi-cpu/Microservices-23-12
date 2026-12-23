markdown
# Spring Boot Microservices Ecosystem with Docker, MinIO & CI/CD on AWS EC2

A containerized **Spring Boot Microservices** backend ecosystem deployed on **AWS EC2** using **Docker Compose**, **GitHub Container Registry (`ghcr.io`)**, and an automated **4-Stage GitHub Actions CI/CD Pipeline**.

---

## Architecture Overview

This project demonstrates a production-style microservices architecture using Netflix OSS, containerized databases, S3-compatible object storage, and automated cloud deployment:

```text
[Developer Push] ──▶ [GitHub Actions Matrix Build] ──▶ [Push Images to GHCR]
                                                               │
                                                               ▼
[Postman / Client] ──▶ [API Gateway :8888] ──▶ [AWS EC2 (Docker Compose)]
                              │
         ┌────────────────────┼────────────────────┐
         ▼                    ▼                    ▼
  [Auth Server :8085]  [Product Service :8084]  [S3 Service :8083]
         │                    │                    │
         └──────▶ [MongoDB :27017]                 └──▶ [MinIO S3 :9000/:9001]
                         ▲
         [Service Discovery (Eureka) :8081]
Use code with caution.

Services Breakdown


Service	Port	Tech Stack & Role
API Gateway
	8888	Netflix Zuul — Centralized entry point and dynamic request routing
Service Discovery
	8081	Netflix Eureka — Service registry and health monitoring
Auth Server
	8085	Spring Security & OAuth2 — Client/User registration and JWT/OAuth token generation
Product Service
	8084	Spring Boot, Feign, Netflix Hystrix — Product CRUD operations with MongoDB
AWS S3 Service
	8083	AWS SDK v2 — Handles Base64 image uploads and deletions in S3/MinIO
MongoDB
	27017	Containerized NoSQL database (auth-db & product-service-db)
MinIO (Local S3)
	9000 / 9001	S3-compatible object storage (spring-demo-products bucket) with Web Console


Key Features Implemented

• Multi-Stage Dockerfiles: All 5 Spring Boot microservices use a two-stage build (maven:3.8.6-openjdk-8 for compiling .jar artifacts and eclipse-temurin:8-jre-alpine for lightweight runtime containers).
• 100% Containerized Infrastructure: Runs MongoDB and MinIO (with an auto-init container minio-init to create and configure public buckets) alongside microservices via docker-compose.yml.
• Automated 4-Stage CI/CD Pipeline (GitHub Actions + GHCR):
	1. Checkout Code from master/main.
	2. Authenticate with GitHub Container Registry (ghcr.io) using GITHUB_TOKEN.
	3. Parallel Matrix Build & Push for all 5 microservices on GitHub-hosted runners (zero build load on EC2).
	4. Deploy to EC2 via SCP & SSH: transfers docker-compose.yml, pulls latest images, updates containers, and prunes unused images.
• Memory-Optimized for Low-RAM Instances: Configured with JVM heap limits (JAVA_TOOL_OPTIONS=-Xmx256m -Xms128m) and 2 GB Swap memory to run smoothly on an AWS t3.small (2 GB RAM) instance.

Prerequisites & Setup


1. Local Testing with Docker Compose

To run the entire stack locally:
bash
docker compose up -d --build
Use code with caution.
• Eureka Dashboard: http://localhost:8081
• MinIO Web Console: http://localhost:9001 (Credentials: minioadmin / minioadmin)
• API Gateway: http://localhost:8888

2. AWS EC2 Setup (t3.small / Ubuntu 24.04 LTS)

1. Launch an Ubuntu EC2 instance (t3.small, 20 GB gp3 storage).
2. Open Inbound Security Group Ports: 22 (SSH), 8081 (Eureka), 8888 (API Gateway), and 9001 (MinIO Console).
3. Use the following EC2 User Data script at launch to configure Docker, Docker Compose, and 2 GB Swap memory:bash
#!/bin/bash
set -e
apt-get update -y
apt-get install -y docker.io docker-compose-v2
systemctl start docker
systemctl enable docker
usermod -aG docker ubuntu
fallocate -l 2G /swapfile
chmod 600 /swapfile
mkswap /swapfile
swapon /swapfile
echo '/swapfile none swap sw 0 0' >> /etc/fstab
mkdir -p /home/ubuntu/spring-boot-microservices
chown -R ubuntu:ubuntu /home/ubuntu/spring-boot-microservices
Use code with caution.

3. GitHub Secrets Configuration

Add the following secrets under Repository Settings > Secrets and variables > Actions:
• EC2_HOST — Public IPv4 address of your EC2 instance
• EC2_USER — ubuntu
• EC2_SSH_KEY — Contents of your .pem private key file

Live API Testing Flow

All requests route through the API Gateway (http://<EC2-PUBLIC-IP>:8888):
1. Register OAuth Client: POST /auth-server/v1/clients
2. Register User: POST /auth-server/v1/users
3. Generate Access Token: POST /auth-server/oauth/token?grant_type=password&username=<user>&password=<pass> (with Basic Auth clientId:clientSecret)
4. Create Product with Image: POST /product-service/v1/products/ (with Authorization: Bearer <token> and Base64 image payload)
5. Verify Storage: Check GET /product-service/v1/products/ for MongoDB persistence and open MinIO Console (:9001) to verify the uploaded image inside the spring-demo-products bucket..
