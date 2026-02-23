# portfolio-website-terraform-jenkins
Terraform Deploy Portfolio Website on AWS with Jenkins CI/CD Pipeline

## Primary Goal

### To design and implement an Infrastructure-as-Code (IaC) solution using Terraform that deploys a portfolio website on AWS with automated CI/CD capabilities, enabling seamless and secure delivery of application updates.


## Project Architecture

```markdown

┌─────────────────────────────────────────────────────────┐
│         Git Webhook Trigger (Code Push)                 │
└──────────────────┬──────────────────────────────────────┘
                   │
        ┌──────────▼──────────┐
        │  Stage 1: Checkout  │
        │   Clone from Git    │
        └──────────┬──────────┘
                   │
        ┌──────────▼──────────┐
        │  Stage 2: Build     │
        │ - npm install/build │
        │ - Create artifacts  │
        └──────────┬──────────┘
                   │
        ┌──────────▼──────────┐
        │  Stage 3: Test      │
        │ - Unit tests        │
        │ - Integration tests │
        │ - Code quality scan │
        └──────────┬──────────┘
                   │
        ┌──────────▼──────────┐
        │ Stage 4: Terraform  │
        │    Plan & Validate  │
        └──────────┬──────────┘
                   │
        ┌──────────▼──────────┐
        │ Stage 5: Deploy     │
        │ - Terraform Apply   │
        │ - Push to S3        │
        │ - Invalidate Cache  │
        └──────────┬──────────┘
                   │
        ┌──────────▼──────────┐
        │ Stage 6: Notify     │
        │   Success/Failure   │
        └─────────────────────┘

```

## AWS Infrastructure Components

### S3 Bucket Configuration

#### * Purpose: Store website static assets (HTML, CSS, JS, images)
#### * Features:

#### - Block all public access (CloudFront serves content)
#### - Versioning enabled
#### - Server-side encryption enabled
#### - Lifecycle policies for cost optimization

### CloudFront Distribution

#### * Purpose: Global CDN for fast content delivery
#### * Features:

#### - Origin: S3 bucket
#### - Origin Access Control (OAC) for secure S3 access

### SSL/TLS Certificate (ACM)

#### * Purpose: Enable HTTPS for secure communication
#### * Features:

#### - AWS Certificate Manager (ACM) certificate
#### - Domain validation
#### - Auto-renewal
#### - CloudFront distribution configured with SSL

### Route 53 (Optional)

#### * Purpose: DNS routing and domain management
#### * Alias records pointing to CloudFront distribution


## Data Flow Architecture

```markdown

Developer Push Code
        │
        ▼
GitHub Webhook
        │
        ▼
Jenkins Pipeline Triggered
        │
        ├─► Checkout Code
        │
        ├─► Build Application
        │
        ├─► Run Tests
        │
        ├─► Terraform Validation
        │
        ├─► Deploy Infrastructure (Terraform Apply)
        │
        ├─► Upload to S3
        │
        ├─► Invalidate CloudFront Cache
        │
        ▼
Website Live on CloudFront (HTTPS)

```

## Security Considerations

*  S3 bucket blocking all public access
* CloudFront Origin Access Control (OAC) for authentication
* HTTPS/TLS encryption via ACM
* Terraform state file with encryption and remote backend
* Jenkins credentials management for AWS keys
* Git branch protection rules
* IAM roles and policies following least privilege principle

## Deployment Flow

### 1- Developer pushes code to Git repository
### 2- GitHub Webhook triggers Jenkins pipeline
### 3- Jenkins Agent checks out code
### 4- Build Stage compiles and creates artifacts
### 5- Test Stage executes unit and integration tests
### 6- Terraform Stage validates infrastructure code
### 7- Deploy Stage:

    * terraform apply provisions/updates AWS resources
    * Build artifacts uploaded to S3
    * CloudFront cache invalidated

## Key Features

✅ Fully Automated: Zero-touch deployments on Git push
✅ Infrastructure as Code: All infrastructure versioned in Git
✅ Scalable: CDN ensures global performance
✅ Secure: HTTPS, encryption, and access controls
✅ Cost-Optimized: Serverless architecture, pay-per-use model
✅ Reproducible: Terraform ensures consistent deployments
✅ Monitored: Pipeline logs and notifications for visibility  

## Success Metrics


    * Pipeline execution time < 10 minutes
    * 100% test pass rate before deployment
    * Zero downtime deployments
    * CloudFront cache hit ratio > 90%
    * Infrastructure deployment time < 5 minutes

----------------------------------------------------------------------------------------------

## Deployment Guide:

### Prerequisites

Before starting, ensure you have the following installed and configured:

### Before starting, ensure you have the following installed and configured:


    * Git installed (git --version)
    * Terraform installed (terraform --version - v1.0+)
    * AWS CLI installed and configured (aws --version)
    * Node.js and npm installed (node --version, npm --version)
    * Docker installed (for local Jenkins testing, optional)

### AWS Account Requirements


    * AWS Account with appropriate IAM permissions
    * AWS credentials configured (aws configure)
    * Domain name (optional, for custom domain)

### GitHub Account


    * GitHub account with repository access
    * Personal Access Token (PAT) for Jenkins integration

### Jenkins Server

    * Jenkins server running and accessible
    * Jenkins plugins installed (see Jenkins Setup section)

### Phase 1: GitHub Repository Setup

#### Step 1.1: Create GitHub Repository

#### Step 1.2: Clone Repository Locally

#### Step 1.3: Create Project Directory Structure

#### Step 1.4: Create .gitignore

### Phase 2: Create Application Files

#### Step 2.1: Create Portfolio Website index.html file

#### Step 2.2: Create package.json

#### Step 2.3: Commit Application Files

### Phase 3: Create Terraform Infrastructure Code

#### Step 3.1: Create variables.tf

#### Step 3.2: Create outputs.tf

#### Step 3.3: Create main.tf

#### Step 3.4: Create terraform.tfvars

#### Step 3.5: Commit Terraform Files

### Phase 4: Create Jenkins CI/CD Pipeline

#### Step 4.1: Create Jenkinsfile

### Phase 5: Jenkins Configuration & Setup

```markdown

Step 5.1: Jenkins Plugin Installation

Log into Jenkins UI and navigate to Manage Jenkins → Plugin Manager

Install the following plugins:

    ✅ Git plugin
    ✅ Pipeline plugin
    ✅ AWS Steps plugin (or AWS Credentials plugin)
    ✅ Terraform plugin
    ✅ Email Extension plugin
    ✅ GitHub Integration plugin


Step 5.2: Configure AWS Credentials in Jenkins

    Navigate to Manage Jenkins → Manage Credentials
    Click Global credentials (unrestricted)
    Click Add Credentials
    Select Kind: AWS Credentials
    Enter:
        Access Key ID: Your AWS Access Key
        Secret Access Key: Your AWS Secret Key
        ID: aws-credentials
        Description: AWS Credentials for portfolio deployment


Step 5.3: Create Jenkins Pipeline Job

    Click New Item
    Enter Job Name: portfolio-website-pipeline
    Select Pipeline
    Click OK


Step 5.4: Configure Pipeline Job

In the Pipeline job configuration:

General Tab:

    ✅ Check "GitHub project"
    Enter Project URL: https://github.com/YOUR-USERNAME/portfolio-website-terraform-jenkins
    ✅ Check "Build when a change is pushed to GitHub"


Pipeline Tab:

    Select Definition: "Pipeline script from SCM"
    Select SCM: Git
    Enter Repository URL: https://github.com/YOUR-USERNAME/portfolio-website-terraform-jenkins.git
    Enter Branch: */main
    Enter Script Path: Jenkinsfile


Click Save

Step 5.5: Configure GitHub Webhook

    Go to your GitHub repository settings
    Navigate to Webhooks
    Click Add webhook
    Enter:
        Payload URL: http://your-jenkins-server.com/github-webhook/
        Content type: application/json
        Events: Select "Push events" and "Pull requests"
    Click Add webhook

```

### Phase 6: Initial AWS Setup

#### Step 6.1: Create terraform.tfvars

#### Step 6.2: Initialize Terraform Locally

```bash
cd terraform

# Initialize Terraform
terraform init

# Validate configuration
terraform validate

# Plan deployment (preview)
terraform plan -out=tfplan
```

#### Step 6.3: Review Plan Output

```bash

# Review what will be created
terraform plan

# Output should show:
# - 1 S3 bucket
# - 1 CloudFront distribution
# - 1 bucket policy
# - 1 public access block configuration
# etc.

```

### Phase 7: Manual Deployment (First Time)

#### Step 7.1: Deploy Infrastructure

```bash
cd terraform

# Apply Terraform configuration
terraform apply tfplan

# Wait for completion (usually 5-10 minutes)
# CloudFront distribution takes longest
```

#### 
Step 7.2: Verify Outputs
```bash
# Get deployment outputs
terraform output

# Expected outputs:
# s3_bucket_name = "my-portfolio-unique-name-xxxx"
# cloudfront_distribution_id = "E1234ABCD..."
# website_url = "https://d12345.cloudfront.net"
```

#### Step 7.3: Deploy Website Content
```bash
# Get bucket name
BUCKET_NAME=$(terraform output -raw s3_bucket_name)

# Upload website files
aws s3 sync ../src s3://${BUCKET_NAME}/ --region us-east-1

# Verify upload
aws s3 ls s3://${BUCKET_NAME}/ --recursive
```

#### Step 7.4: Invalidate CloudFront Cache

```bash
# Get distribution ID
DISTRIBUTION_ID=$(terraform output -raw cloudfront_distribution_id)

# Invalidate cache
aws cloudfront create-invalidation \
    --distribution-id ${DISTRIBUTION_ID} \
    --paths "/*" \
    --region us-east-1
```

#### Step 7.5: Test Website

```bash
# Get website URL
WEBSITE_URL=$(terraform output -raw website_url)

# Test access
curl -I ${WEBSITE_URL}

# Open in browser
# Navigate to the URL shown in outputs
```

### Phase 8: Automated Deployment via Jenkins

#### Step 8.1: Trigger First Pipeline Run

```bash
# Make a test commit to trigger Jenkins
git add .
git commit -m "test: Trigger initial Jenkins pipeline"
git push origin main

# Monitor Jenkins:
# 1. Go to Jenkins UI
# 2. Watch the build execute in real-time
# 3. Check logs in Console Output

```

#### Step 7.5: Test Website
```bash
# Get website URL
WEBSITE_URL=$(terraform output -raw website_url)

# Test access
curl -I ${WEBSITE_URL}

# Open in browser
# Navigate to the URL shown in outputs
```

### Phase 8: Automated Deployment via Jenkins

#### Step 8.1: Trigger First Pipeline Run

```bash
# Make a test commit to trigger Jenkins
git add .
git commit -m "test: Trigger initial Jenkins pipeline"
git push origin main

# Monitor Jenkins:
# 1. Go to Jenkins UI
# 2. Watch the build execute in real-time
# 3. Check logs in Console Output
```

#### Step 8.2: Monitor Pipeline Execution

Jenkins pipeline will execute all stages:



    ✅ Checkout code
    ✅ Install dependencies
    ✅ Build
    ✅ Test
    ✅ Terraform plan
    ✅ Terraform apply
    ✅ Deploy to S3
    ✅ Invalidate CloudFront
    ✅ Verify deployment


### Phase 9: Verification & Testing

#### Step 9.1: Verify Website Deployment

```bash

# Get website URL
cd terraform
WEBSITE_URL=$(terraform output -raw website_url)

# Test connectivity
curl -I ${WEBSITE_URL}

# Should return:
# HTTP/2 200 OK
# Content-Type: text/html
# X-Cache: Hit from cloudfront

# Test HTTPS enforcement
curl -I http://d12345.cloudfront.net/ | grep Location
# Should redirect to HTTPS
```

#### Step 9.2: Verify S3 & CloudFront

```bash

# Verify S3 bucket
aws s3 ls s3://${BUCKET_NAME}/ --recursive

# Check CloudFront distribution status
aws cloudfront get-distribution \
    --id ${DISTRIBUTION_ID} \
    --query 'Distribution.DistributionConfig.Enabled'
# Should return: true
```

#### Step 9.3: Performance Testing

```bash
# Check cache behavior
curl -I -H "CloudFront-Viewer-HTTP-Version: 2.0" ${WEBSITE_URL}

# Look for these headers:
# X-Cache: Hit from cloudfront
# Age: <value>
# Cache-Control: public, max-age=3600

```


