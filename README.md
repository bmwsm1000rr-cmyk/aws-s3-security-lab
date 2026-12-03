# AWS S3 Security Lab

A small AWS CloudFormation learning lab for a private general-purpose S3 bucket. The template makes its bucket controls explicit, uses an account-regional namespace for bucket naming, and documents read-only AWS CLI checks.

> **Study note:** This starter was drafted with AI assistance. It has not been deployed to or validated in a live AWS account; review and validate the controls in a disposable sandbox before treating it as finished work.

## Architecture

![Diagram of the caller, TLS-deny bucket policy, private S3 bucket, and configured security controls](architecture.svg)

The diagram reflects the resources in `template.yaml`. IAM permissions are granted outside this template.

## Controls

| Control | Implementation |
| --- | --- |
| Bucket naming | `BucketNamePrefix` with `BucketNamespace: account-regional` reserves the generated name to this AWS account and Region, so another account cannot recreate it after deletion |
| Public access | All four bucket-level S3 Block Public Access settings are enabled |
| Object ownership | `BucketOwnerEnforced` disables ACL-based access |
| Encryption at rest | Default SSE-S3 encryption for new objects |
| Recovery from accidental overwrites | S3 Versioning is enabled |
| Encryption in transit | Bucket policy denies non-HTTPS requests and requests using TLS below 1.2 for non-AWS service principals |

Both deny statements exclude direct AWS service principals through `aws:PrincipalIsAWSService: false`. AWS documents that network context such as `aws:SecureTransport` and `s3:TlsVersion` can be redacted for service-to-service calls. This exception does not grant access; the service still needs an applicable allow. Review required permissions and authorization context before adding a service integration. See the [AWS S3 policy condition-key examples](https://docs.aws.amazon.com/AmazonS3/latest/userguide/amazon-s3-policy-keys.html).

The [threat model](THREAT_MODEL.md) describes the assumptions and remaining risks.

## Deploy in a sandbox

The stack was not deployed while preparing this repository. Use a throwaway AWS account or sandbox, avoid uploading sensitive data, and review AWS pricing before creating resources. You need AWS CLI credentials and permission to create a CloudFormation stack, an S3 bucket, and a bucket policy.

Account-regional bucket names are unavailable in Middle East (Bahrain) and Middle East (UAE). The example below uses `us-east-1`, which supports this namespace. The fixed prefix permits one stack per account and Region; before creating another stack in the same account and Region, change `BucketNamePrefix` in the template to a unique lowercase prefix. Changing the bucket namespace requires replacing the bucket, so do not treat that change as an in-place migration for a bucket containing data.

Replace `us-east-1` with a supported Region available to your sandbox account:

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

With the default prefix, the `BucketName` output should follow `s3-security-lab-<12-digit-account-id>-<region>-an`. This suffix ties the name to the account and Region; the example deploys to `us-east-1`.

## Validate the template before deploying

Install and run [AWS CloudFormation Linter](https://github.com/aws-cloudformation/cfn-lint) to check the template against CloudFormation resource schemas and linter rules:

```sh
pip install cfn-lint
cfn-lint template.yaml
```

You can also ask the CloudFormation service to parse the template with the AWS CLI:

```sh
aws cloudformation validate-template \
  --template-body file://template.yaml \
  --region us-east-1
```

The AWS CLI command requires AWS credentials. Neither check creates resources. A successful validation does not verify the deployed bucket's runtime state; use the inspection commands below after a sandbox deployment. No validation result is claimed for this repository until these commands are run and recorded.

## Inspect the deployed controls

These AWS CLI commands are read-only. Replace `YOUR_BUCKET_NAME` and the Region with the stack output and your chosen Region.

```sh
aws s3api get-public-access-block --bucket YOUR_BUCKET_NAME --region us-east-1
aws s3api get-bucket-ownership-controls --bucket YOUR_BUCKET_NAME --region us-east-1
aws s3api get-bucket-encryption --bucket YOUR_BUCKET_NAME --region us-east-1
aws s3api get-bucket-versioning --bucket YOUR_BUCKET_NAME --region us-east-1
aws s3api get-bucket-policy --bucket YOUR_BUCKET_NAME --region us-east-1
```

Expected results: every public-access setting is `true`; ownership is `BucketOwnerEnforced`; default encryption is `AES256`; versioning is `Enabled`; and the bucket policy contains the `DenyInsecureTransport` and `DenyLegacyTls` statements.

## Remove the lab

For an empty bucket, delete the CloudFormation stack:

```sh
aws cloudformation delete-stack \
  --stack-name aws-s3-security-lab \
  --region us-east-1
```

If you uploaded objects, remove all current and noncurrent object versions and delete markers before deleting the stack. A versioned bucket cannot be deleted while versions remain. Follow AWS's guide to [deleting object versions](https://docs.aws.amazon.com/AmazonS3/latest/userguide/DeletingObjectVersions.html).

## References

- [Amazon S3 bucket namespaces](https://docs.aws.amazon.com/AmazonS3/latest/userguide/gpbucketnamespaces.html)
- [Amazon S3 security best practices](https://docs.aws.amazon.com/AmazonS3/latest/userguide/security-best-practices.html)
- [AWS::S3::Bucket CloudFormation reference](https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/aws-resource-s3-bucket.html)
- [Blocking public access to Amazon S3](https://docs.aws.amazon.com/AmazonS3/latest/userguide/access-control-block-public-access.html)
- [AWS S3 bucket policy condition keys and service-principal exceptions](https://docs.aws.amazon.com/AmazonS3/latest/userguide/amazon-s3-policy-keys.html)
- [Using IAM policies to require secure transport](https://docs.aws.amazon.com/AmazonS3/latest/userguide/security_iam_service-with-iam.html)
- [Validate CloudFormation templates with cfn-lint](https://github.com/aws-cloudformation/cfn-lint)
- [Validate a CloudFormation template with the AWS CLI](https://docs.aws.amazon.com/cli/latest/reference/cloudformation/validate-template.html)
