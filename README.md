# AWS Three-Tier Reference Infrastructure (Terraform)

[![Terraform CI](https://github.com/expertnafees-hub/aws-three-tier-architecture/actions/workflows/terraform-ci.yml/badge.svg)](https://github.com/expertnafees-hub/aws-three-tier-architecture/actions/workflows/terraform-ci.yml)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

A multi-AZ AWS foundation in Terraform: public load balancer, private auto-scaled compute, isolated database, no SSH anywhere, and alarms that page someone when targets fail.

It is a reference build, not a client system. It was deployed and verified in a sandbox AWS account on 2026-10-15 (`us-east-1`). Evidence is in [docs/VALIDATION.md](docs/VALIDATION.md).

---

## The problem it solves

Most small teams start on AWS with a single EC2 instance that has a public IP, an SSH key shared in Slack, and a database password in a `.env` file. It works until the instance dies, a key leaks, or someone has to explain the setup to an auditor.

This repo is the version I'd move that team to first:

- Compute that replaces itself when it fails health checks
- No inbound SSH and no shared keys
- A database that is unreachable from the internet and whose password never appears in code or Terraform state
- Alarms on the signals that actually mean users are affected

## Architecture

```mermaid
flowchart TB
  Client["Client"] -->|"HTTP, optional HTTPS"| ALB["Application Load Balancer<br/>public subnets, 2 AZs"]
  DNS["Route 53 + ACM<br/>(optional)"] -.-> ALB
  ALB -->|"HTTP 80"| ASG["Auto Scaling Group<br/>private subnets, min 2 / max 4"]
  ASG -->|"outbound only"| NAT["NAT Gateway per AZ"]
  ASG -.->|"3306"| RDS["RDS MySQL 8.0<br/>isolated subnets"]
  RDS -.-> SM["Secrets Manager<br/>(RDS-managed password)"]
  ASG --> CW["CloudWatch alarms + dashboard"]
  CW --> SNS["SNS alerts"]
  SSM["SSM Session Manager"] -.->|"operator access, no SSH"| ASG
```

| Tier | Subnets (default) | What runs there | Routing |
|---|---|---|---|
| Public | `10.0.1.0/24`, `10.0.2.0/24` | ALB, NAT Gateways | Internet Gateway |
| App | `10.0.10.0/24`, `10.0.11.0/24` | EC2 (Nginx) in an ASG | Same-AZ NAT Gateway |
| Data | `10.0.20.0/24`, `10.0.21.0/24` | RDS MySQL | Local only |

## Key engineering decisions

**One NAT Gateway per AZ.** If an AZ goes down, instances in the other AZ keep their outbound path. The trade-off is cost: the two NAT Gateways are the largest line item. A single NAT saves roughly $33/month and is a reasonable choice for non-critical environments.

**No SSH, no bastion.** Instances have no key pair and no port 22 rule. Operators connect through SSM Session Manager, which is IAM-controlled and logged. IMDSv2 is required on every instance to block SSRF-style credential theft from the metadata endpoint.

**The database password is never in Terraform.** RDS generates and stores the master password in Secrets Manager (`manage_master_user_password = true`). Terraform never receives it, so it can't leak through code, plan output, or state.

**Self-healing compute.** The ASG uses ELB health checks, so an instance that stops serving gets replaced even if EC2 thinks it's healthy. Launch template changes roll out through instance refresh with 50% minimum healthy capacity.

**Deterministic plans.** The AMI is a required input with no `most_recent` lookup, so a plan run today and one run next week produce the same result. The AWS provider is pinned to an exact version and the CI actions are pinned to commit SHAs.

**Security scanning is visible, not hidden.** tfsec runs on every PR in advisory mode. The 10 remaining findings are listed and explained in [docs/AUDIT.md](docs/AUDIT.md) instead of suppressed. Most are deliberate for a public web tier (public ALB, 0.0.0.0/0 on 80/443).

## Security and cost controls

| Control | Implementation |
|---|---|
| Network isolation | Data tier has no internet route. App tier accepts traffic only from the ALB security group. DB accepts 3306 only from the app security group |
| Operator access | SSM Session Manager, no SSH |
| Instance metadata | IMDSv2 required |
| Encryption at rest | Encrypted gp3 root volumes, encrypted RDS storage |
| Secrets | RDS-managed master password in Secrets Manager. Optional read policy is scoped to that single secret ARN and off by default |
| Load balancer | Drops invalid HTTP headers. Optional ACM certificate with HTTP to HTTPS 301 redirect |
| Alerting | 4 CloudWatch alarms to SNS: target 5xx, p95 latency over 1s, unhealthy hosts, ASG CPU over 80% |
| Backups | 7-day RDS automated backups |

**Estimated cost (`us-east-1`, defaults):** roughly $120–130/month before data transfer. About half of that is the two NAT Gateways. The rest is the ALB, two `t3.micro` instances, a `db.t3.micro` instance, and public IPv4 charges. Check the [AWS Pricing Calculator](https://calculator.aws/) for your region before deploying.

## Deploy

**Prerequisites:** Terraform >= 1.5, AWS CLI v2, credentials for a sandbox account.

```bash
git clone https://github.com/expertnafees-hub/aws-three-tier-architecture.git
cd aws-three-tier-architecture

# Latest Amazon Linux 2023 AMI for your region
AMI_ID=$(aws ssm get-parameter \
  --name /aws/service/ami-amazon-linux-latest/al2023-ami-kernel-default-x86_64 \
  --query Parameter.Value --output text)

cat > terraform.tfvars <<EOF
aws_region   = "us-east-1"
project_name = "three-tier-demo"
ec2_ami_id   = "${AMI_ID}"
alarm_email  = "you@example.com"
EOF

terraform init
terraform plan -out=tfplan
terraform apply tfplan

terraform output application_url
```

**Validate without an AWS account** (this is what CI runs):

```bash
terraform init -backend=false
terraform fmt -check -recursive
terraform validate
```

**Failure drill:** [scripts/chaos_test.sh](scripts/chaos_test.sh) probes the ALB once per second while you terminate an instance, and records what users would have seen. The runbook is in [docs/CHAOS_RECOVERY_TEST.md](docs/CHAOS_RECOVERY_TEST.md).

**Tear down:**

```bash
terraform plan -destroy -out=destroy.tfplan
terraform apply destroy.tfplan
```

Teardown skips the final DB snapshot (lab setting). Back up anything you need first.

## Known limitations

- The app tier serves a static Nginx page. It does not query the database. The point of the repo is the infrastructure, not the app.
- State is local by default. There is no remote backend configured yet.
- CI validates and scans but does not plan or apply. There is no deployment pipeline.
- RDS is Single-AZ by default (`db_multi_az = true` turns on a standby). Deletion protection is off and the final snapshot is skipped so the lab can be torn down cleanly.
- App-tier egress is broad. No VPC endpoints, flow logs, WAF, or ALB access logs.
- Scaling is fixed-range (2–4) with no load-based policy. The CPU alarm notifies but doesn't scale.

## What I'd add for a production team

1. **Remote state:** S3 backend with versioning, encryption, and S3-native locking (`use_lockfile = true`). One state per environment.
2. **Keyless deploys:** a GitHub Actions workflow that assumes an IAM role through OIDC, posts `terraform plan` on every PR, and applies on merge behind a protected environment. The trust policy would be scoped to `repo:<org>/<repo>:environment:production`.
3. **Data safety:** Multi-AZ RDS, deletion protection, final snapshots, and a tested restore (documented with real timings).
4. **Cost at scale:** VPC endpoints for S3, SSM, and Secrets Manager to cut NAT data-processing charges.
5. **Scaling and visibility:** target-tracking scaling on ALB requests per target, ALB access logs, VPC flow logs, and RDS alarms (CPU, free storage, connections).
6. **Edge protection:** AWS WAF with managed rule groups and rate limiting in front of the ALB.

## Repository map

| File | Purpose |
|---|---|
| `vpc.tf` | VPC, subnets, route tables, NAT Gateways |
| `security_groups.tf` | Tier-to-tier traffic rules |
| `alb.tf` | Load balancer, listeners, target group |
| `compute.tf` | Launch template, ASG, instance refresh |
| `database.tf` | RDS MySQL |
| `iam.tf` | Instance role (SSM, optional secret read) |
| `dns_acm.tf` | Optional Route 53 + ACM |
| `cloudwatch.tf` | Alarms, dashboard, SNS |
| `.github/workflows/terraform-ci.yml` | fmt, validate, shell lint, tfsec |

---

Built by [Nafees Ur Rehman](https://www.linkedin.com/in/nafees-ur-rehman556/). I take AI workflows from prototype to production on AWS. MIT licensed.
