# Secure Amazon SNS Notification System

A minimal AWS CLI workflow for creating an SNS topic, subscribing an email endpoint, publishing a message, and restricting publish access with IAM.

## Prerequisites
- AWS CLI v2 configured with a named profile.
- IAM permissions to create/manage SNS resources and IAM policies.
- A verified email address for the subscription.

## Usage
```bash
export AWS_PROFILE=dev
export AWS_REGION=ap-south-1
bash scripts/create_topic.sh
```
The script prints the topic ARN. Confirm the email subscription using the confirmation message delivered by SNS.

Publish:
```bash
TOPIC_ARN="arn:aws:sns:ap-south-1:123456789012:dev-notifications" AWS_PROFILE=dev AWS_REGION=ap-south-1 bash scripts/publish_message.sh
```

## IAM policy
`iam/publish-topic-policy.json` is an example identity policy. Replace the account ID and topic ARN placeholders before use. Attach it to a dedicated publisher role/user, not a broad administrator identity.

## Security
- Use IAM roles for workloads rather than long-lived access keys.
- Restrict `sns:Publish` to the exact topic ARN.
- Avoid putting sensitive data in notification messages.
- SNS email subscriptions must be confirmed by the recipient.
