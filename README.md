# Keeps Light

A small note-taking app (Node.js, Express, MySQL) with its AWS infrastructure written in Terraform. The app is kept simple so the project can focus on networking, containers and a managed database.

## Architecture

```mermaid
flowchart LR
    user([User]) -->|HTTP 80| alb[Application Load Balancer]
    subgraph vpc[VPC across two availability zones]
        subgraph public[Public subnets]
            alb --> ecs[ECS tasks on EC2<br/>Auto Scaling group, 1 to 2 instances]
        end
        subgraph private[Private subnets]
            rds[(RDS MySQL, Multi-AZ)]
        end
        ecs -->|3306| rds
    end
    ecr[(ECR image)] --> ecs
    ecs --> cw[CloudWatch]
```

- The database is not publicly accessible. Only the app's security group can reach it.
- EC2 instances are in public subnets. App traffic reaches them only from the load balancer; SSH is limited to your IP.
- There is no CI/CD pipeline. You build and push the image by hand.

## Tools

Terraform, AWS (VPC, ALB, ECS on EC2, ECR, RDS, IAM, CloudWatch), Docker, Docker Compose, Node.js 18, Express, MySQL 8.0.

## Run locally

Needs Docker with Compose.

```bash
docker compose up --build
```

Open http://localhost:3000.

## Deploy to AWS

This creates billable resources. Needs an AWS account, the AWS CLI, Terraform, Docker and an EC2 key pair. The steps use `us-east-1`.

```bash
cd terraform
cp terraform.tfvars.example terraform.tfvars   # set db_password, my_ip and key_name
terraform init

# The task definition does not create its log group, so create it first
aws logs create-log-group --log-group-name /ecs/keeps-light --region us-east-1

# Create the image repository, then build and push
terraform apply -target=aws_ecr_repository.keeps_light
ECR_URL=$(terraform output -raw ecr_repository_url)
aws ecr get-login-password --region us-east-1 | docker login --username AWS --password-stdin "${ECR_URL%/*}"
docker build --platform linux/amd64 -t "$ECR_URL:latest" ..
docker push "$ECR_URL:latest"

# Create everything else
terraform apply
terraform output alb_dns_name
```

To remove it:

```bash
terraform destroy
aws logs delete-log-group --log-group-name /ecs/keeps-light --region us-east-1
```

The image repository must be empty before `terraform destroy` can delete it.

## What I built and what came from others

I wrote the commits in this repository: the application, the Dockerfile and the Terraform. The app uses open-source packages listed in `package.json`, and its idea and look follow Google Keep.

## Known limits

- HTTP only, with no TLS.
- The app has no login, so anyone with the address can read and change notes.
- The database password is passed to the container as a plain environment variable. It should come from Secrets Manager.
- RDS automated backups are not configured, and no final snapshot is taken on deletion.
- The service uses the EC2 launch type, not the capacity provider, so ECS does not scale the instances with demand.
- The service asks for two 512 MB tasks, but the group starts with one `t3.micro`. The second task may not fit.
- No automatic rollback for a failed deployment.
- Node.js 18 and the Amazon Linux 2 ECS image are past end of support.
