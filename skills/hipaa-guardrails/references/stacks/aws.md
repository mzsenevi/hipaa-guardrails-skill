# AWS checks

Last reviewed: 2026-12-03. Use together with generic.md. Service eligibility changes, so always check the current AWS list instead of relying on memory.

## Detecting this stack

serverless.yml, template.yaml (SAM), cdk.json, terraform files with the aws provider, amplify/ folder, @aws-sdk packages, boto3, Lambda handler files.

## Account level

- **BAA** (Blocker if missing): the AWS BAA is accepted through AWS Artifact, for the account or the organization. Confirm with the user which accounts are covered.
- **Eligible services only** (Blocker if PHI reaches a non-eligible service): PHI may only be stored, processed or transmitted with services on the HIPAA Eligible Services list. Check the list for every service that touches PHI, including supporting ones (logging, queues, email, hosting).
- **Separate accounts or environments**: keep PHI workloads in their own account or clearly separated environment, with dev and test using synthetic data.
- **CloudTrail** (Warning if off): enabled in all regions, log file validation on, logs in a protected bucket. Consider data events for S3 buckets holding PHI.
- **Root and IAM users**: MFA on root and all human users; prefer SSO or roles over long-lived access keys.

## Lambda

- **Logs** (Warning; check BAA coverage): anything printed goes to CloudWatch Logs. Do not log event bodies, query results or records. Set a retention period on each log group and consider KMS encryption for log groups.
- **Least-privilege roles**: one execution role per function, scoped to the specific tables, buckets and keys it needs.
- **Secrets**: use Secrets Manager or SSM Parameter Store (SecureString), not plain environment variables or code.
- **Networking**: functions that reach databases in a VPC run in private subnets.
- **Event payloads**: retries, dead-letter queues and async invocation destinations keep copies of events. Protect and expire them.
- **Callers**: when another system (for example a Next.js app or a database webhook) calls a Lambda, authenticate the caller and pass the end user's identity so the function can scope data. A shared static API key in a client app is a Blocker.

## API Gateway

- Authorizers (Cognito, JWT or Lambda) on every PHI route; no unauthenticated routes that return PHI.
- TLS only. Use custom domains with a modern TLS policy.
- Access logs without request or response bodies.
- Throttling and, if public, AWS WAF.

## S3

- **Block Public Access** on (Blocker if a PHI bucket is public).
- **Encryption**: default encryption on; SSE-KMS where key control or audit of key use matters.
- **TLS only**: a bucket policy that denies requests where aws:SecureTransport is false.
- **Presigned URLs** (Warning if long): short expiry, generated only after an authorization check.
- **Versioning and lifecycle**: versioning for recovery; lifecycle rules that match the retention policy, including old versions.
- **Object keys**: no names or identifiers in keys, since keys show up in logs.

## RDS and Aurora

- **Encryption at rest** (Blocker if off): must be enabled when the instance or cluster is created; existing unencrypted databases need a snapshot, encrypted copy and restore.
- **TLS required**: force SSL connections (for example rds.force_ssl for PostgreSQL) and verify certificates in clients.
- **Not publicly accessible**; security groups limited to app subnets.
- **Backups**: automated backups and snapshots encrypted, retention set, restore tested.
- **Database auditing**: consider pgaudit or the engine's audit features for access to PHI tables, sent to protected logs.

## DynamoDB

- Encryption at rest is on by default; choose the key type deliberately.
- Fine-grained IAM conditions if different principals may see different items.
- Point in time recovery enabled.
- Streams carry item data; consumers must be covered and must not log records.

## KMS

- Key policies limit who can use and administer keys; separate admin and usage permissions.
- Key rotation enabled where supported.
- CloudTrail records key usage; review unusual decrypt activity.

## Messaging and notifications

- **SES, SNS, Pinpoint and similar**: check eligibility for your use. Keep message bodies minimal; SMS and push are not private channels.
- **SQS**: server-side encryption on; messages with PHI expire; dead-letter queues protected.

## Identity

- **Cognito**: MFA for clinician and admin users, sensible token lifetimes, advanced security features if available on your plan.
- **Account recovery**: recovery flows cannot be abused to take over accounts.

## Amplify Hosting and front ends

- Confirm the hosting service is on the eligible list and covered by the BAA before PHI passes through server-side rendering or functions.
- Server-side logs from SSR go to CloudWatch; same rules as Lambda logs.
- Do not cache PHI pages at the CDN.

## Sources

- AWS, HIPAA compliance: https://aws.amazon.com/compliance/hipaa-compliance/
- AWS, HIPAA Eligible Services Reference: https://aws.amazon.com/compliance/hipaa-eligible-services-reference/
- AWS whitepaper, Architecting for HIPAA Security and Compliance on Amazon Web Services: search docs.aws.amazon.com/whitepapers for the current version
- AWS Artifact (BAA): https://aws.amazon.com/artifact/
