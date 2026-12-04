# Three-Tier WordPress on AWS

## Introduction

This project was built to create a **highly available and secure WordPress website** that delivers
fast loading times for global users, with a fully automated deployment pipeline using
AWS CloudFormation and GitHub Actions.

Many traditional web solutions rely on server-based architectures that are expensive to scale,
difficult to secure, and slow for international users. The goal of this project was to demonstrate
how a fully cloud-native architecture can solve these challenges while maintaining performance,
security, and reliability.

---

## Architecture & Tech Stack

### Architecture Overview

![Architecture](architecture.png)

### AWS Services Used

| Service | Purpose |
|---------|---------|
| **Amazon VPC** | Isolated network with public, private app, and private database subnets across 2 AZs |
| **Amazon EC2 + Auto Scaling** | WordPress instances in private subnets, min 2 / max 3 across AZs |
| **Amazon RDS MySQL** | Primary database (us-east-1a) + read replica (us-east-1b) |
| **Amazon ElastiCache Redis** | Object cache to reduce RDS load and speed up page delivery |
| **Amazon EFS** | Shared file system for WordPress `wp-content` across all instances |
| **Application Load Balancer** | Distributes traffic across WordPress instances |
| **Amazon CloudFront** | Global content delivery network for low-latency access |
| **AWS WAF** | Protection against SQL injection and cross-site scripting |
| **AWS Certificate Manager** | SSL/TLS certificates for HTTPS |
| **AWS Secrets Manager** | Secure storage of RDS credentials |
| **Amazon CloudWatch** | Monitoring dashboard for EC2, RDS, and ALB metrics |
| **AWS Backup** | Daily backups of RDS, EFS, and EC2 with cross-region copy to us-west-2 |
| **GitHub Actions** | CI/CD pipeline for automated CloudFormation deployments |

### Request Flow

1. Users enter the website domain in their browser.
2. **CloudFront** checks for cached content at the nearest edge location.
3. If cached, content is delivered immediately. If not, CloudFront forwards the request to the ALB.
4. **WAF** inspects and filters requests before content is served.
5. **ACM** encrypts the connection using HTTPS.
6. **ALB** routes the request to a healthy WordPress EC2 instance.
7. **WordPress** checks **Redis** for a cached response — cache hits skip the database entirely.
8. On a cache miss, **HyperDB** routes read queries to the **RDS read replica** and writes to the **RDS primary**.
9. Uploaded media and shared content are read from / written to **EFS**, shared across all instances.

### Key Architecture Benefits

- **Highly available** — WordPress instances and RDS span two Availability Zones
- **Scalable** — Auto Scaling Group adjusts capacity automatically (min 2, max 3)
- **Secure by default** — WAF, HTTPS, private subnets, Secrets Manager, least-privilege IAM
- **Globally fast** — CloudFront CDN caches content at edge locations worldwide
- **Shared state** — EFS ensures uploads, plugins, and themes are consistent across all instances
- **Reduced DB load** — Redis object cache and RDS read replica share the read traffic
- **Fully automated** — one `git push` to `main` deploys the entire stack via GitHub Actions
- **Disaster recovery** — daily AWS Backup with 30-day retention and cross-region copy to us-west-2

---

## Infrastructure Layout

### VPC: `10.0.0.0/16` (us-east-1)

| Tier | AZ 1 (us-east-1a) | AZ 2 (us-east-1b) | What's inside |
|------|-------------------|-------------------|---------------|
| **Public** | `10.0.0.0/24` | `10.0.1.0/24` | ALB nodes, NAT Gateway (AZ 1 only) |
| **App / Server (private)** | `10.0.10.0/24` | `10.0.11.0/24` | WordPress EC2, EFS mount targets, Redis |
| **Database (private)** | `10.0.20.0/24` | `10.0.21.0/24` | RDS primary (1a), RDS read replica (1b) |

---

## Deployment Instructions

This project is deployed using AWS CloudFormation to make the setup simple and repeatable.

### Prerequisites

- An AWS account
- AWS CLI installed and configured
- A registered domain name (optional, but recommended)
- GitHub account (for the automated CI/CD pipeline)

### Deployment Steps

#### 1. Clone the Repository

```bash
git clone https://github.com/Govinder-1992/three-tier-wordpress.git
cd three-tier-wordpress
```

#### 2. Add AWS Credentials to GitHub Secrets

In your GitHub repo: **Settings → Secrets and variables → Actions**

Add these two secrets:
- `AWS_ACCESS_KEY_ID`
- `AWS_SECRET_ACCESS_KEY`

#### 3. Push to Main to Deploy

Every push to `main` automatically triggers the GitHub Actions workflow which:
- Lints the CloudFormation template with cfn-lint
- Validates the template with AWS CloudFormation
- Deploys the full stack
- Prints all stack outputs (URLs, endpoints)

```bash
git push origin main
```

#### 4. (Optional) Enable Cross-Region Backups

Create a backup vault in your DR region first:

```bash
aws backup create-backup-vault \
  --backup-vault-name three-tier-backup-vault-dr \
  --region us-west-2
```

Then deploy with the cross-region copy enabled:

```bash
aws cloudformation deploy \
  --template-file vpc-three-tier.yaml \
  --stack-name three-tier-vpc \
  --region us-east-1 \
  --capabilities CAPABILITY_NAMED_IAM \
  --parameter-overrides \
    CopyDestinationBackupVaultArn=arn:aws:backup:us-west-2:<account-id>:backup-vault:three-tier-backup-vault-dr
```

#### 5. Get the Website URL

After deployment completes, retrieve the CloudFront distribution URL from the CloudFormation outputs:

```bash
aws cloudformation describe-stacks \
  --stack-name three-tier-vpc \
  --region us-east-1 \
  --query "Stacks[0].Outputs" \
  --output table
```

#### 6. Access the Website

Open the CloudFront URL or custom domain in your browser.
Your WordPress website is now live and globally accessible.

---

## Teardown

To destroy all resources and stop all billing:

```bash
# 1. Empty the backup vault (required before stack delete)
aws backup list-recovery-points-by-backup-vault \
  --backup-vault-name three-tier-backup-vault \
  --region us-east-1 \
  --query "RecoveryPoints[].RecoveryPointArn" --output text

# 2. Delete each recovery point, then delete the stack
aws cloudformation delete-stack \
  --stack-name three-tier-vpc \
  --region us-east-1

# 3. Delete the DR vault (us-west-2)
aws backup delete-backup-vault \
  --backup-vault-name three-tier-backup-vault-dr \
  --region us-west-2

# 4. Force-delete the DB credentials secret
aws secretsmanager delete-secret \
  --secret-id three-tier-db-credentials \
  --force-delete-without-recovery \
  --region us-east-1
```

---

## Impact & Value

### Technical Impact

- Improved performance using CloudFront global CDN caching and Redis object cache
- Read/write splitting with HyperDB routes reads to the replica, reducing primary DB load
- Enhanced security using WAF managed rules and SSL/TLS encryption end to end
- Shared `wp-content` on EFS keeps all Auto Scaling instances fully consistent
- Lower operational costs with fully managed AWS services — no servers to patch or maintain

### Business Value

- Fast page load times for global users via CloudFront edge locations worldwide
- Zero-downtime deployments via ALB health checks and rolling ASG update policy
- Automated daily backups with 30-day retention and cross-region disaster recovery
- One `git push` deploys the entire infrastructure — no manual steps required
- Scalable architecture ready for traffic spikes without any manual intervention

### Key Learnings

- Designing multi-tier, multi-AZ cloud architectures on AWS
- Implementing secure WordPress deployments with shared EFS storage and Redis object caching
- Configuring database read/write splitting with HyperDB and an RDS read replica
- Automating infrastructure deployments end-to-end with GitHub Actions and CloudFormation
- Setting up cross-region disaster recovery with AWS Backup

---

⭐ If you found this project helpful, feel free to star the repository!
