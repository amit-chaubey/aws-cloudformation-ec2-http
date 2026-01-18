# AWS CloudFormation VPC and EC2 Infrastructure

This project demonstrates Infrastructure as Code using AWS CloudFormation to deploy a complete VPC with public and private subnets, NAT Gateway, and an EC2 instance running Apache HTTP server.

## Architecture

![CloudFormation Visual](images/image.png)

## What This Deploys

The CloudFormation template creates:

- VPC with DNS support enabled
- Two public subnets across different availability zones
- Two private subnets across different availability zones
- Internet Gateway for public subnet internet access
- NAT Gateway for private subnet outbound internet access
- Route tables and associations for public and private subnets
- EC2 instance in public subnet running Amazon Linux 2023
- Security group allowing SSH (22) and HTTP (80) traffic
- Apache web server installed and configured via UserData

## Services Used

- AWS CloudFormation
- Amazon EC2
- Amazon VPC
- AWS Systems Manager Parameter Store for AMI resolution

## Key Features

- Uses SSM Parameter Store to fetch the latest Amazon Linux 2023 AMI dynamically
- No hardcoded AMI IDs, making it region safe and future proof
- Parameterized configuration for VPC CIDR, subnets, instance type, and key pair
- Environment tagging for resource organization
- Fully deployable via AWS CLI

## Prerequisites

- AWS account with appropriate permissions
- AWS CLI installed and configured
- EC2 Key Pair created in your region
- Permissions to create VPC, EC2, NAT Gateway, and Security Group resources

## Deploy

```bash
aws cloudformation deploy \
  --template-file main.yaml \
  --stack-name vpc-ec2-stack \
  --parameter-overrides \
    KeyPairName=your-key-name \
  --capabilities CAPABILITY_NAMED_IAM
```

Optional parameters with defaults:
- Environment (default: dev)
- VpcCidr (default: 10.0.0.0/16)
- PublicSubnet1Cidr (default: 10.0.1.0/24)
- PublicSubnet2Cidr (default: 10.0.2.0/24)
- PrivateSubnet1Cidr (default: 10.0.11.0/24)
- PrivateSubnet2Cidr (default: 10.0.12.0/24)
- InstanceType (default: t3.micro)

## Verify

Retrieve stack outputs:

```bash
aws cloudformation describe-stacks \
  --stack-name vpc-ec2-stack \
  --query "Stacks[0].Outputs"
```

Test the web server using the EC2PublicIP output:

```bash
curl http://<EC2PublicIP>
```

Expected output:

```
<h1>Hello from EC2 Instance - <hostname></h1>
```

## Clean Up

```bash
aws cloudformation delete-stack --stack-name vpc-ec2-stack
```

Note: The stack deletion will remove all created resources including the VPC, subnets, NAT Gateway, and EC2 instance.

