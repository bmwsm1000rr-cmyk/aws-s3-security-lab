# Threat model

This is a preliminary threat model for a small learning lab. It covers one general-purpose S3 bucket created by `template.yaml`; it is not a production security assessment.

## Assets and trust boundaries

- **Assets:** objects stored in the bucket and the bucket's access and data-protection settings.
- **Trust boundary:** the AWS account and the identity that deploys the CloudFormation stack.
- **Assumption:** the lab starts empty and contains no sensitive or production data.

The template does not create an IAM user, role, or identity policy. The permissions of the deploying identity and any account- or organization-level controls remain outside this stack.

## Threats and controls

| Threat | Control in this lab | Remaining consideration |
| --- | --- | --- |
| Anonymous access granted through public ACLs or a public bucket policy | All four bucket-level S3 Block Public Access settings are enabled; ACLs are disabled with `BucketOwnerEnforced` ownership. | Review account and organization controls, IAM policies, and any future policy changes as well. |
| Another account recreates a deleted bucket name and receives requests intended for the old bucket | `BucketNamespace: account-regional` reserves the generated name to this AWS account and Region. | Account-regional bucket names are unavailable in Middle East (Bahrain) and Middle East (UAE). The fixed prefix permits one matching stack per account and Region. |
| Requests reach S3 over HTTP or TLS below 1.2 | `DenyInsecureTransport` denies requests when `aws:SecureTransport` is false; `DenyLegacyTls` denies requests when `s3:TlsVersion` is below 1.2. Both apply to non-AWS service principals. | Direct AWS service principals are excluded because AWS can redact network context on service-to-service calls. This exception does not grant access; the service still needs an applicable allow. Review authorization context when adding an integration. |
| New objects are uploaded without an encryption header | The bucket has default SSE-S3 encryption. | This sets the default encryption behavior; this lab does not enforce one algorithm against every possible explicit upload header. |
| An object is overwritten or deleted by mistake | Versioning keeps prior object versions. | Versioning is not an immutable backup and can increase storage costs. Without lifecycle rules, old versions can accumulate indefinitely. A principal with sufficient permissions can delete versions. |
| A credential with bucket permissions is compromised | No identity permissions are granted by this stack. | Least-privilege IAM, MFA, credential controls, monitoring, and incident response must be designed separately. |
| Unauthorized activity goes undetected | Not covered by this template. | Add and review CloudTrail data events or another suitable audit strategy for a real workload. |

## Related AWS Security Hub CSPM controls

This is a documentation mapping between settings in `template.yaml` and related [AWS Security Hub CSPM controls](https://docs.aws.amazon.com/securityhub/latest/userguide/s3-controls.html). It is not a Security Hub scan result, a finding, or a compliance claim. The stack has not been deployed.

| Control reference | Related setting in this lab |
| --- | --- |
| **S3.5 — Require requests to use TLS** | The bucket policy denies non-HTTPS requests and TLS versions below 1.2 for non-AWS service principals. |
| **S3.8 — Block public access** | All four bucket-level Block Public Access settings are enabled. |
| **S3.12 — Do not use ACLs to manage access** | `BucketOwnerEnforced` disables ACLs for the bucket. |
| **S3.14 — Enable versioning** | Bucket versioning is enabled. |

The template does not configure **S3.1 account-level Block Public Access**, **S3.9 server access logging**, **S3.10/S3.13 lifecycle rules**, or **S3.17 AWS KMS encryption**. It uses default SSE-S3 encryption instead. These controls are intentionally outside this small lab; evaluate them against a workload's requirements before using a design in a real environment.

## Out of scope

This lab does not configure account-wide S3 Block Public Access, IAM policies, KMS keys, CloudTrail data events, server access logging, lifecycle rules, replication, backup, network boundaries, or alerting. Those controls depend on workload requirements and account design.

## References

- [Namespaces for general purpose buckets](https://docs.aws.amazon.com/AmazonS3/latest/userguide/gpbucketnamespaces.html)
- [AWS::S3::Bucket CloudFormation reference](https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/aws-resource-s3-bucket.html)
- [Amazon S3 security best practices](https://docs.aws.amazon.com/AmazonS3/latest/userguide/security-best-practices.html)
- [AWS S3 bucket policy condition keys and service-principal exceptions](https://docs.aws.amazon.com/AmazonS3/latest/userguide/amazon-s3-policy-keys.html)
