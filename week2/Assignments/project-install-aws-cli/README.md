# Create and Verify an AWS Account Using the CLI

### 1. Configure AWS CLI

After creating an AWS account through the AWS Management Console and creating an IAM user with appropriate permissions, configure the AWS CLI:

```bash
aws configure
```

Enter your AWS Access Key ID, Secret Access Key, default region and output format when prompted.

### 2. Verify AWS Authentication

Check which AWS identity is currently authenticated:

```bash
aws sts get-caller-identity
```

This displays the AWS account ID, user or role ARN and unique identity identifier.

### 3. Verify a Specific IAM User

Retrieve details about a specific IAM user:

```bash
aws iam get-user --user-name Ravi
```

To display only the username:

```bash
aws iam get-user --user-name Ravi --query 'User.UserName' --output text
```

Expected output:

```text
Ravi
```
### Completion Criteria

![AWS Version](Images/AWS-CLI-confirm.png)

![IAM Userss](Images/IAM-User.png)


### Summary

These commands demonstrate successful AWS CLI configuration, authentication and IAM user verification. The IAM user must have the necessary permissions to execute these commands.