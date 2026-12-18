# Project – AWS CLI: IAM User

## Part 1: Create an IAM User

Created a new IAM user using the AWS CLI:

```bash
aws iam create-user --user-name ravi-iam-lab
```

![Create IAM User](Images/IAM-Create-User.png)

Verified the new user by listing all IAM users:

```bash
aws iam list-users
```

![Verify IAM User](Images/verify-user-creation.png)

## Part 2: Attach an IAM Policy

Attached the AWS managed `AmazonS3ReadOnlyAccess` policy to grant read-only S3 permissions:

```bash
aws iam attach-user-policy --user-name ravi-iam-lab --policy-arn arn:aws:iam::aws:policy/AmazonS3ReadOnlyAccess
```

![Attach IAM Policy](Images/attach-policy.png)

Verified the attached policy:

```bash
aws iam list-attached-user-policies --user-name ravi-iam-lab
```

![Verify Policy Attachment](Images/verify-policy-attachement.png)

## Part 3: Enable Programmatic Access

Generated access keys to enable programmatic AWS access:

```bash
aws iam create-access-key --user-name ravi-iam-lab
```

![Create Access Key](Images/create-access-key.png)

**Result:** Successfully created an IAM user, attached an AWS managed policy, verified permissions and generated access keys using the AWS CLI.