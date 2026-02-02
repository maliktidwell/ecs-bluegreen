# ECS Blue/Green Deployment with Terraform + CodeDeploy + Docker

This project demonstrates a **zero-downtime Blue/Green deployment** on AWS using:

- **Amazon ECS (Fargate)**
- **Application Load Balancer (ALB)**
- **AWS CodeDeploy (Blue/Green traffic shifting)**
- **Amazon ECR (Docker image registry)**
- **Terraform Infrastructure as Code**
- **S3 ALB Access Logs**

The deployment strategy allows safe production releases by shifting traffic from an existing **Blue** version to a new **Green** version without downtime.

---

## Architecture Overview

### Traffic Flow

- **ALB Listener :80** → Production Traffic (Blue → Green)
- **ALB Listener :9000** → Test Traffic (Green validation)
- CodeDeploy manages task sets and performs automated traffic shifting.

---

## Features

- Fully automated AWS infrastructure provisioned with Terraform
- Docker container versioning (`v1`, `v2`) stored in ECR
- Blue/Green deployment orchestration with CodeDeploy
- Separate target groups for Blue and Green environments
- ALB access logs delivered to S3
- Zero-downtime traffic cutover

---

## Project Structure

```bash
ecs-bluegreen/
│
├── app/
│   ├── Dockerfile
│   └── index.html
│
├── terraform/
│   ├── vpc.tf
│   ├── alb.tf
│   ├── ecs.tf
│   ├── codedeploy.tf
│   ├── ecr.tf
│   ├── iam.tf
│   ├── s3.tf
│   ├── outputs.tf
│   ├── variables.tf
│   ├── providers.tf
│   ├── appspec.yaml
│   └── appspec.json

Deployment Steps
1. Provision Infrastructure
cd terraform
terraform init
terraform apply
Terraform outputs:
ALB DNS Name
ECR Repository URL

2. Build and Push Docker Image (v1)
cd ../app

docker buildx build \
  --platform linux/amd64 \
  -t <ECR_REPO_URL>:v1 \
  --push .

3. Deploy Version 2 (Green Release)
Update index.html:
<h1>Green Version v2</h1>
Push v2:
docker buildx build \
  --platform linux/amd64 \
  -t <ECR_REPO_URL>:v2 \
  --push .

Update ECS task definition:
terraform apply -var="image_tag=v2"

Trigger CodeDeploy deployment:
aws deploy create-deployment \
  --application-name ecs-bluegreen-cd-app \
  --deployment-group-name ecs-bluegreen-cd-dg \
  --revision file://appspec.json \
  --region us-east-2

Validation URLs
Environment	URL
Production (Blue/Green)	http://<alb_dns>
Test Listener (Green)	http://<alb_dns>:9000

Observability
ALB Access Logs stored in S3:
alb-access-logs/AWSLogs/...

Cleanup
To destroy all resources:
terraform destroy
Note: ECR repositories must be emptied before deletion.

Skills Demonstrated:
- Terraform Infrastructure as Code
- ECS Fargate container deployments
- Blue/Green release strategies
- AWS CodeDeploy traffic shifting
- Docker image versioning + ECR
- Production logging via S3
