# Stream Lambda Logs to S3

**Status: idea / design. Not built yet.**

An AWS CDK stack that copies Lambda logs from CloudWatch into S3 automatically. Logs are kept cheaply for as long as you need them and can be searched with SQL.

---

## The problem

CloudWatch Logs is great for looking at recent logs, but it gets expensive to keep logs for months or years, and it's awkward to search across many functions at once. Teams often need old logs for audits, debugging or reporting.

## The idea

Stream every log line to S3 as it's written. S3 storage is cheap, it can move old files to even cheaper storage automatically, and Athena can query the files with plain SQL.

```mermaid
flowchart LR
    A[Lambda functions] --> B[CloudWatch Logs]
    B -->|subscription filter| C[Kinesis Data Firehose]
    C -->|batched, compressed| D[(S3 bucket<br/>by date)]
    D --> E[Athena<br/>SQL queries]
    D -->|after 90 days| F[(Glacier)]
```

1. **Subscription filter:** CloudWatch forwards new log events from chosen log groups.
2. **Firehose:** batches and compresses them, then writes to S3.
3. **S3:** files are stored in date folders (`year/month/day`), so queries stay fast and cheap.
4. **Lifecycle rule:** moves old logs to Glacier, then deletes them after a set time.
5. **Athena:** query any time range with SQL, e.g. "all errors from `payment-handler` last March".

## What the stack will create

| Resource | Purpose |
| - | - |
| S3 bucket | Encrypted, private log storage with a lifecycle rule |
| Kinesis Data Firehose | Buffers and delivers logs to S3 |
| CloudWatch subscription filters | One per Lambda log group you choose |
| IAM roles | Least-privilege access for CloudWatch → Firehose → S3 |
| Glue table + Athena workgroup | Makes the logs queryable with SQL |

## Planned settings

| Setting | Example | Meaning |
| - | - | - |
| `logGroups` | `/aws/lambda/orders-*` | Which Lambda log groups to stream |
| `retentionDays` | `365` | When logs are deleted from S3 |
| `glacierAfterDays` | `90` | When logs move to cheaper storage |
| `filterPattern` | `""` (everything) | Optionally keep only some lines, e.g. errors |

---

Built by [Dulaj Appuhamy](https://github.com/DulajDil) with AWS CDK (TypeScript).
