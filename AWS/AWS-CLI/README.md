#  AWS Command Line Interface (AWS CLI)

### Learn • Configure • Manage • Automate

This section documents my hands-on learning of the AWS Command Line Interface (AWS CLI), starting from installation and configuration to managing AWS services and automating cloud operations.

##  Learning Objectives

- Understand AWS CLI architecture and working principles.
- Install and configure AWS CLI on macOS.
- Understand AWS credentials, profiles and regions.
- Interact with AWS services using CLI commands.
- Manage AWS infrastructure through command-line operations.
- Automate AWS tasks using shell scripting.
- Integrate AWS CLI into DevOps and CI/CD pipelines.

---

## Environment & Prerequisites

| Component | Details |
|---|---|
| Operating System | macOS |
| AWS CLI | Version 2 |
| AWS Account | Personal AWS account |
| Terminal | macOS Terminal |
| Authentication | IAM credentials / IAM Identity Center |
| Default Region | us-east-1 |
| Default Output | JSON |

---

## Learning Modules

| # | Module | Topics | Status |
|---|---|---|---|
| 01 | [Installation & Configuration](01-installation-and-configuration.md) | Installation, verification, credentials and profiles | 🚧 In Progress |
| 02 | [AWS CLI Architecture](02-aws-cli-architecture.md) | CLI architecture, command structure, configuration files | 🔜 Upcoming |
| 03 | [IAM & STS Commands](03-iam-and-sts.md) | Identity verification, IAM and STS operations | 🔜 Upcoming |
| 04 | [EC2 Commands](04-ec2-commands.md) | Describe, start, stop and terminate instances | 🔜 Upcoming |
| 05 | [S3 Commands](05-s3-commands.md) | Buckets, upload, download and sync | 🔜 Upcoming |
| 06 | [VPC Commands](06-vpc-commands.md) | VPCs, subnets, route tables and security groups | 🔜 Upcoming |
| 07 | [Bash Automation](07-bash-automation.md) | Shell scripting and AWS CLI automation | 🔜 Upcoming |

---

##  Security Best Practices

- Never use AWS root account access keys for CLI operations.
- Prefer IAM roles or IAM Identity Center where applicable.
- Follow the principle of least privilege.
- Never commit AWS access keys or secret keys to GitHub.
- Use named profiles to manage multiple AWS environments.
- Protect local AWS configuration and credentials files.

---

## Hands-on Practice

All commands and exercises are performed using my personal AWS learning environment.

The objective is to understand how AWS resources can be inspected, created, managed and automated through the command line.

---

## Official References

- [AWS CLI Documentation](https://docs.aws.amazon.com/cli/latest/userguide/)
- [AWS CLI Installation Guide](https://docs.aws.amazon.com/cli/latest/userguide/getting-started-install.html)
- [AWS CLI Command Reference](https://docs.aws.amazon.com/cli/latest/reference/)
- [AWS CLI Configuration](https://docs.aws.amazon.com/cli/latest/userguide/cli-configure-files.html)

---

**Learning Status:** In Progress

**Focus:** AWS CLI for DevOps & Cloud Automation

