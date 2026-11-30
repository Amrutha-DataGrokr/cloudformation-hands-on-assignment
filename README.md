# AWS CloudFormation – S3 Hands-on Assignment

This repository contains two AWS CloudFormation YAML templates demonstrating Infrastructure as Code (IaC) using Amazon S3.

## Templates

### 1. `s3-cloudformation.yaml`

Creates an S3 bucket with the following configurations:

- Bucket name provided through a parameter.
- S3 Versioning enabled.
- S3 Transfer Acceleration controlled through a Boolean-like parameter (`true`/`false`).
- Conditional configuration using CloudFormation Conditions and `!If`.
- HTTPS-only bucket policy to deny insecure transport.
- Resource tagging using the `Name` tag.

### 2. `s3-cloudformation-changeset.yaml`

Demonstrates CloudFormation Change Sets by modifying an existing S3 bucket stack.

- Retrieves the existing stack template.
- Adds an `Environment` tag to the S3 bucket.
- Validates the updated template.
- Creates and reviews an `UPDATE` Change Set.
- Executes the Change Set and verifies the stack update.

## AWS Services Used

- AWS CloudFormation
- Amazon S3
- AWS CLI
- IAM

## Region

`ap-south-1` (Asia Pacific – Mumbai)

## Key Concepts Practiced

- CloudFormation YAML templates
- Parameters and Conditions
- Intrinsic functions (`!Ref`, `!Equals`, `!If`, `!GetAtt`, `!Sub`)
- S3 Versioning and Transfer Acceleration
- S3 Bucket Policies
- Conditional resource creation
- CloudFormation Change Sets
- Stack updates and resource replacement analysis
- Resource cleanup

## Validation

Templates were validated using the AWS CLI:

```powershell
aws cloudformation validate-template `
    --template-body file://s3-cloudformation.yaml `
    --region ap-south-1
```

## Note

The hands-on exercises were performed using AWS CLI and CloudFormation in the `ap-south-1` region. Test stacks and S3 resources were deleted after completing the exercises.