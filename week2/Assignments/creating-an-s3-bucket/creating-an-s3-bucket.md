## Exercise 2: Creating an S3 Bucket

Created an S3 bucket using the AWS CLI:

```bash
aws s3 mb s3://rg-s3-2026
```

![Creating S3 Bucket](Images/s3-bucket-create.png)

## Exercise 3: Listing S3 Buckets

Listed existing S3 buckets and filtered the output:

```bash
aws s3 ls | grep rg-s3-2026
```

This lists all S3 buckets, then filters the output to show only lines containing the bucket name `rg-s3-2026` you created.

![Listing S3 Buckets](Images/listing-s3-bucket.png)

## Exercise 4: Uploading a File to S3

Created a text file and added content using Nano. I made a mistake naming the  file so I corrected to the right file name

```bash
touch text.txt
mv text.txt test.txt
nano test.txt
```
![Creating test.txt](Images/creating-test-mistake-correction.png)
![Adding Text to test.txt](Images/adding-text-test.png)




Uploaded the file to the S3 bucket:

```bash
aws s3 cp test.txt s3://rg-s3-2026
```

![Uploading File to S3](Images/upload-test-to-s3.png)

Verified the upload by listing bucket contents:

```bash
aws s3 ls s3://rg-s3-2026/
```

![Verifying S3 Contents](Images/verify-contents-s3.png)

**Result:** Successfully created an S3 bucket, listed and filtered buckets, created a text file, uploaded it to S3 and verified its presence using the AWS CLI.