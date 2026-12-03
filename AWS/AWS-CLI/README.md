# AWS CLI

This folder is a beginner-friendly path for learning to use the AWS Command Line Interface (AWS CLI) to inspect and manage AWS resources. Start with setup, learn how commands and credentials work, then move on to individual services and automation.

## Learning sequence

1. **Install and configure the CLI.** Set up AWS CLI v2, verify it, and choose a safe authentication method and profile.
2. **Understand the command structure.** Learn how AWS CLI commands, options, output formats, profiles, and regions fit together.
3. **Check your identity and permissions.** Use IAM and STS commands to understand which account and identity your CLI session is using.
4. **Explore core services.** Practice read-only discovery first, then learn common EC2, S3, and VPC operations.
5. **Automate carefully.** Use Bash to repeat routine commands only after you understand their effects and have added appropriate checks.

## Prerequisites

- An AWS account for hands-on practice. Some exercises can create billable resources.
- A terminal and AWS CLI version 2. Installation steps vary by operating system.
- Credentials for a dedicated IAM user or, preferably where available, IAM Identity Center or an assumed role. Avoid root-user access keys.
- A basic understanding of the AWS account, region, and resources you intend to use.

The examples in this collection use `us-east-1` and JSON as defaults where relevant. Check each command and your local configuration before running it; your settings may differ.

## Guides

| Guide | What it covers |
| --- | --- |
| [Installation & Configuration](<Installation & Configuration.md>) | Installing AWS CLI v2, checking the installation, and getting started with configuration. |
| [AWS CLI Architecture](<AWS CLI Architecture.md>) | The CLI command pattern and how commands, configuration, credentials, profiles, and regions work together. |
| [IAM & STS Commands](<IAM & STS Commands.md>) | Identifying the active AWS account and caller, and exploring identity and access related operations. |
| [EC2 Commands](<EC2 Commands.md>) | Finding and managing EC2 instances, including start, stop, and terminate operations. |
| [S3 Commands](<S3 Commands.md>) | Working with buckets and objects, including listing, copying, syncing, and deletion. |
| [VPC Commands](<VPC Commands.md>) | Inspecting VPCs, subnets, route tables, and security groups. |
| [Bash Automation](<Bash Automation.md>) | Building shell scripts around AWS CLI commands, with checks and repeatable workflows. |

## Safe use

AWS CLI commands act directly on the account and region selected by your credentials and configuration. Before any change:

- Confirm the identity with `aws sts get-caller-identity`, and check the profile and region that will be used.
- Prefer read-only `describe`, `list`, and `get` commands while learning. Review the target resource IDs and command options before making changes.
- Treat `terminate-instances`, `delete-*`, `s3 rm`, and recursive sync or copy operations as destructive. Check what they will affect; use a dry-run option when the command supports one.
- Be especially careful with S3 bucket deletion: buckets may contain data, and removing objects can be irreversible. Back up anything you need and verify the bucket name before deleting.
- Use least-privilege credentials, never put access keys in scripts or commit them to Git, and remove practice resources when finished to avoid ongoing charges.

Not every AWS CLI command supports a dry run. When it does not, verify the target and impact using read-only commands before proceeding.

## Official references

- [AWS CLI User Guide](https://docs.aws.amazon.com/cli/latest/userguide/)
- [Install AWS CLI](https://docs.aws.amazon.com/cli/latest/userguide/getting-started-install.html)
- [AWS CLI Command Reference](https://docs.aws.amazon.com/cli/latest/reference/)
- [AWS CLI configuration files](https://docs.aws.amazon.com/cli/latest/userguide/cli-configure-files.html)
