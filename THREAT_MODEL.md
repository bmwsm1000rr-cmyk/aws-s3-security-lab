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
| Requests reach S3 over unencrypted HTTP | The bucket policy explicitly denies requests when `aws:SecureTransport` is false. | Clients must use HTTPS. Service integrations should be checked before adding them. |
| New objects are uploaded without an encryption header | The bucket has default SSE-S3 encryption. | This sets the default encryption behavior; this lab does not enforce one algorithm against every possible explicit upload header. |
| An object is overwritten or deleted by mistake | Versioning keeps prior object versions. | Versioning is not an immutable backup and can increase storage costs. A principal with sufficient permissions can delete versions. |
| A credential with bucket permissions is compromised | No identity permissions are granted by this stack. | Least-privilege IAM, MFA, credential controls, monitoring, and incident response must be designed separately. |
| Unauthorized activity goes undetected | Not covered by this template. | Add and review CloudTrail data events or another suitable audit strategy for a real workload. |

## Out of scope

This lab does not configure account-wide S3 Block Public Access, IAM policies, KMS keys, CloudTrail data events, server access logging, lifecycle rules, replication, backup, network boundaries, or alerting. Those controls depend on workload requirements and account design.
