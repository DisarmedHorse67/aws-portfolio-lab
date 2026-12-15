# Cost log

Budget: $5.00 per month.
Hard stop: if forecast spend passes $5, destroy everything tagged
`lifecycle=lab` and start no new lab until next month.
Figures come from the Billing console and Cost Explorer (grouped by
service; data can lag by about a day). No account IDs in this file.

Annual charges (domain registration) are counted at one twelfth per month,
and the hard-stop rule applies to the counted total, not to the one-time
payment. AAmounts include tax, assigned to the service that generated it. Planned
and ceiling values were set with an allowance for tax (about 16% on my
bill), and the line ceilings add up to the $5.00 cap. Every line is read
from the same source each month.

## Budget lines (from the plan)

| Line | Planned | Ceiling |
| --- | --- | --- |
| Domain registration | 1.55 | 1.55 |
| Route 53 hosted zone | 0.58 | 0.58 |
| Site and backend | 0.58 | 0.75 |
| Logging and analysis | 0.50 | 0.75 |
| GuardDuty | 0.75 | 0.75 |
| Lab sessions | 0.50 | 0.62 |
| Other / unmapped | 0.00 | 0.00 |
| **Total** | **4.46** | **5.00** |

## Service-to-line mapping

| Line | AWS services counted here |
| --- | --- |
| Domain registration | Route 53 domain registration |
| Route 53 hosted zone | Route 53 hosted zone and DNS queries |
| Site and backend | S3 (site bucket), CloudFront, CloudFront Functions, Lambda, DynamoDB, API Gateway, SNS, EventBridge |
| Logging and analysis | CloudTrail, S3 (log-archive and Athena results buckets), Athena, Glue Data Catalog, CloudWatch Logs |
| GuardDuty | GuardDuty |
| Lab sessions | EC2, EBS, Elastic IPs and public IPv4 addresses, VPC Flow Logs, data transfer during labs, lab Route 53 private zone |
| Other / unmapped | Anything not listed above, with a note saying what it was |

## 2026-11

Status: closed
Month total: $2.77 of $5.00

| Line | Planned | Ceiling | Actual | Note |
| --- | --- | --- | --- | --- |
| Domain registration | 1.55 | 1.55 | 1.55 | Billed $18.56 once (domain plus tax) on 2026-11-25; counted at one twelfth (18.56 / 12 = 1.55) |
| Route 53 hosted zone | 0.58 | 0.58 | 1.00 | Over ceiling by $0.50: I did not delete the first zone (created in the management account on 2026-11-25) within 12 hours (also no taxes were aplied this month), so both zones were charged. Deleted 2026-11-27 |
| Site and backend | 0.58 | 0.75 | 0.00 | |
| Logging and analysis | 0.50 | 0.75 | 0.22 | S3 requests: Tier1 $0.21 and Tier2 $0.01. Likely CloudTrail delivery and Terraform state activity (not confirmed per bucket) |
| GuardDuty | 0.75 | 0.75 | 0.00 | |
| Lab sessions | 0.50 | 0.62 | 0.00 | |
| Other / unmapped | 0.00 | 0.00 | 0.00 | |
| **Total** | **4.46** | **5.00** | **2.77** | |

### Checkpoints

- 2026-11-04, end of Phase 0: baseline $0.00, alerts set at $1, $3, $5.
- 2026-11-24, end of Phase 1: month to date $0.14.
- 2026-11-25: domain purchased; hosted zone created in the wrong account.
- 2026-11-27: DNS moved to a zone in the workload account; the first zone was deleted.


### Lab sessions

| Date | Lab | Hours up | Est. cost | Destroyed and verified? |
| --- | --- | --- | --- | --- |

### Alerts and anomalies

- 2026-11-16: Cost Anomaly Detection email. S3, 11-12 to 11-16,
  $0.05 against an expected $0.00. Likely cause: first S3 request charges from log delivery and Terraform runs (not confirmed per bucket). No security or configuration issue
  found. Action: none; watch the S3 request line in December.

### Lessons and changes
- - Registering a domain in Route 53 automatically creates a hosted zone in
  the account that registers it. I kept DNS in another account and left
  the automatic zone for more than 12 hours, so it was charged $0.50.
  Change: when the zone lives elsewhere, create the new zone, point the
  name servers to it, and delete the automatic zone within 12 hours.
  Check the account (`aws sts get-caller-identity`) before any purchase.
- Annual charges are counted at one twelfth a month. The first-year domain
  cost is $1.55 a month, so the domain line and total were updated.
- S3 request charges appear from the first month because of log delivery
  and Terraform state locking; budget about $0.20 to $0.25 for them.

### Month-end reconciliation

- [x] Cost Explorer grouped by service: every charge is placed in a line.
- [x] The lines add up to the bill total, with one explained difference:
  the bill total is $19.78 (domain $18.56 billed once, plus $1.22 of
  other charges); the counted total is $2.77 because the domain is
  counted at $1.55 a month.
- [x] "Other / unmapped" is $0.00.

## 2026-12

Status: in progress
Month total: $2.32 of $5.00 as of 2026-12-15

| Line | Planned | Ceiling | Actual | Note |
| --- | --- | --- | --- | --- |
| Domain registration | 1.55 | 1.55 | 1.55 | Counted at one twelfth of $18.56 (domain plus tax); no payment this month |
| Route 53 hosted zone | 0.58 | 0.58 | 0.58 | $0.50 zone plus $0.08 tax; one zone only, old zone deleted |
| Site and backend | 0.58 | 0.75 | 0.00 | |
| Logging and analysis | 0.50 | 0.75 | 0.19 | $0.16 plus $0.03 tax on S3 |
| GuardDuty | 0.75 | 0.75 | 0.00 | |
| Lab sessions | 0.50 | 0.62 | 0.00 | |
| Other / unmapped | 0.00 | 0.00 | 0.00 | |
| **Total** | **4.46** | **5.00** | **2.32** | |

### Checkpoints
- 2026-12-15, mid-month: $2.32 counted, nothing unexpected.

### Lab sessions

| Date | Lab | Hours up | Est. cost | Destroyed and verified? |
| --- | --- | --- | --- | --- |

### Alerts and anomalies
- None so far.

### Lessons and changes
- 

### Month-end reconciliation

- [ ] Cost Explorer grouped by service: every charge is placed in a line.
- [ ] The lines add up to the bill total (or the difference is explained).
- [ ] "Other / unmapped" is $0.00, or its cause is written in the note.