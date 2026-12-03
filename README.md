# AWS S3 Security Lab

A small AWS CloudFormation learning lab for a private general-purpose S3 bucket. The template makes its bucket controls explicit, and the guide includes read-only AWS CLI checks.

> **Study note:** This starter was drafted with AI assistance. It has not been deployed to or validated in a live AWS account; review and validate the controls in a disposable sandbox before treating it as finished work.

## Controls

| Control | Implementation |
| --- | --- |
| Public access | All four bucket-level S3 Block Public Access settings are enabled |
| Object ownership | `BucketOwnerEnforced` disables ACL-based access |
| Encryption at rest | Default SSE-S3 encryption for new objects |
| Recovery from accidental overwrites | S3 Versioning is enabled |
| Encryption in transit | Bucket policy denies requests that do not use TLS |

The [threat model](THREAT_MODEL.md) describes the assumptions and remaining risks.

## Deploy in a sandbox

The stack was not deployed while preparing this repository. Use a throwaway AWS account or sandbox, avoid uploading sensitive data, and review AWS pricing before creating resources. You need AWS CLI credentials and permission to create a CloudFormation stack, an S3 bucket, and a bucket policy.

Replace `us-east-1` with a region available to your sandbox account:

```sh
aws cloudformation deploy \
  --template-file template.yaml \
  --stack-name aws-s3-security-lab \
  --region us-east-1
```

Read the generated bucket name from the stack outputs:

```sh
aws cloudformation describe-stacks \
  --stack-name aws-s3-security-lab \
  --region us-east-1 \
  --query "Stacks[0].Outputs" \
  --output table
```

## Inspect the deployed controls

These AWS CLI commands are read-only. Replace `YOUR_BUCKET_NAME` and the region with the stack output and your chosen region.

```sh
aws s3api get-public-access-block --bucket YOUR_BUCKET_NAME --region us-east-1
aws s3api get-bucket-ownership-controls --bucket YOUR_BUCKET_NAME --region us-east-1
aws s3api get-bucket-encryption --bucket YOUR_BUCKET_NAME --region us-east-1
aws s3api get-bucket-versioning --bucket YOUR_BUCKET_NAME --region us-east-1
aws s3api get-bucket-policy --bucket YOUR_BUCKET_NAME --region us-east-1
```

Expected results: every public-access setting is `true`; ownership is `BucketOwnerEnforced`; default encryption is `AES256`; versioning is `Enabled`; and the bucket policy contains the `DenyInsecureTransport` statement.

## Remove the lab

For an empty bucket, delete the CloudFormation stack:

```sh
aws cloudformation delete-stack \
  --stack-name aws-s3-security-lab \
  --region us-east-1
```

If you uploaded objects, remove all current and noncurrent object versions and delete markers before deleting the stack. A versioned bucket cannot be deleted while versions remain. Follow AWS's guide to [deleting object versions](https://docs.aws.amazon.com/AmazonS3/latest/userguide/DeletingObjectVersions.html).

## References

- [Amazon S3 security best practices](https://docs.aws.amazon.com/AmazonS3/latest/userguide/security-best-practices.html)
- [AWS::S3::Bucket CloudFormation reference](https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/aws-resource-s3-bucket.html)
- [Blocking public access to Amazon S3](https://docs.aws.amazon.com/AmazonS3/latest/userguide/access-control-block-public-access.html)
- [Using IAM policies to require secure transport](https://docs.aws.amazon.com/AmazonS3/latest/userguide/security_iam_service-with-iam.html)
