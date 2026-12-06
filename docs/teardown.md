# AWS teardown plan

**Done Dec 6, 2026** (steps 1 and 3–7). The table was backed up to `tmp/teardown-backup/` (git-ignored). The `fridgesense/ring-app` secret can be restored until Jan 5, 2027. Step 2 (Ring and Alexa+) has to be done by hand. No friction-log entry was needed.

**Not before Nov 20, 2026.** Judging runs Nov 9–20 and winners are announced around Dec 3; keep the stack up and the fridge in use until then.

Steps 3–5 delete resources: run them only with Jayson's OK. Never touch the shared CDK bootstrap (`CDKToolkit`, its assets bucket and ECR repo) or the other projects' stacks and CloudFront distributions in the account.

## What's deployed (checked Nov 5, 2026, us-east-1)

- **Stack `FridgeSense`**: 8 Lambdas, Step Functions, HTTP API, CloudFront (`FridgeSense app`), S3 buckets `fridgesense-site-*` and `fridgesense-stills-*`, DynamoDB, 2 secrets, budget, SNS topic and 3 alarms, 2 EventBridge rules (token refresh and MCP warm-up), log groups.
- **Kept by the stack on delete (`Retain`)**: DynamoDB table `fridgesense` and secret `fridgesense/ring-app`.
- **Outside the stack**: two `/aws/lambda/FridgeSense-Custom…` log groups, created by CDK's custom resources.

## Steps

### 1. Back up (optional)

- Export the table, e.g. `aws dynamodb scan --table-name fridgesense > backup.json`. Keep the file out of git.
- Save any stills or charts you want from the PWA.

### 2. Disconnect outside services

So nothing keeps calling a dead endpoint:

- Ring developer portal: delete the webhook subscription and the private app, or revoke its credentials. Cancel the Ring subscription if no longer needed.
- Alexa+: remove the FridgeSense MCP connection, plus Fire TV if linked.

### 3. Delete the stack

Use CloudFormation directly: `cdk destroy` synthesizes the app first, which needs `-c alertEmail=…` and may rebuild the PWA bundle.

```bash
set -a; source .env; set +a; aws cloudformation delete-stack --stack-name FridgeSense --region us-east-1 && aws cloudformation wait stack-delete-complete --stack-name FridgeSense --region us-east-1
```

The in-stack auto-delete custom resources empty both S3 buckets before removing them.

### 4. Delete the retained resources

```bash
set -a; source .env; set +a; aws dynamodb delete-table --table-name fridgesense --region us-east-1
```

```bash
set -a; source .env; set +a; aws secretsmanager delete-secret --secret-id fridgesense/ring-app --region us-east-1
```

The secret keeps the default 30-day recovery window.

### 5. Clean up leftovers

Delete the two `/aws/lambda/FridgeSense-Custom…` log groups, then list `/fridgesense*` log groups again and delete any that remain:

```bash
set -a; source .env; set +a; aws logs describe-log-groups --region us-east-1 --query 'logGroups[?contains(logGroupName,`FridgeSense`) || contains(logGroupName,`fridgesense`)].logGroupName' --output text
```

### 6. Verify

- `FridgeSense` is gone from `aws cloudformation list-stacks`.
- No `fridgesense-*` buckets, secrets or table remain; the `FridgeSense app` CloudFront distribution is gone.
- A day or two later, Cost Explorer shows Lambda, Bedrock and Secrets Manager charges flat. The stack's budget alert is deleted with the stack, so this check replaces it.

### 7. Update the repo

- Tick the "After judging" item in [submission-checklist.md](submission-checklist.md).
- Note in the README that the live demo is offline.
- Add a [friction log](friction-log.md) entry for anything that goes wrong.
