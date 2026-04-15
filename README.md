# AWS IAM Security Hardening

A collection of IAM policies, audit scripts, and best-practice configurations used to harden AWS account security across multi-account environments.

## What This Project Does

- Enforces **least-privilege IAM policies** across AWS accounts
- **Detects overly permissive roles** (wildcard * permissions) using an audit script
- **Enforces MFA** for all human IAM users via a policy condition
- Applies **Service Control Policies (SCPs)** to restrict high-risk actions at the organisation level
- Generates a **compliance report** of all IAM users, roles, and their last activity

## Results Achieved

- Reduced unauthorised access incidents by **40%**
- Eliminated all wildcard (*) permission roles from production accounts
- Enforced MFA for 100% of human IAM users

## Project Structure

```
project1-iam-hardening/
├── README.md
├── policies/
│   ├── enforce-mfa-policy.json         # Denies all actions if MFA not present
│   ├── least-privilege-ec2.json        # Least-privilege policy for EC2 operations
│   ├── least-privilege-s3-readonly.json # Read-only S3 access policy
│   └── scp-restrict-high-risk.json     # SCP to block high-risk actions org-wide
└── scripts/
    ├── iam-audit.sh                    # Audits all IAM users and roles for issues
    └── generate-iam-report.py          # Generates CSV report of IAM activity
```

## How to Use

### 1. Apply the MFA enforcement policy
```bash
aws iam put-user-policy \
  --user-name <username> \
  --policy-name EnforceMFA \
  --policy-document file://policies/enforce-mfa-policy.json
```

### 2. Run the IAM audit script
```bash
chmod +x scripts/iam-audit.sh
./scripts/iam-audit.sh
```

### 3. Generate IAM activity report
```bash
pip install boto3
python scripts/generate-iam-report.py
```

## Requirements

- AWS CLI configured with appropriate permissions
- Python 3.x with boto3 installed
- IAM permissions: `iam:ListUsers`, `iam:ListRoles`, `iam:GetPolicy`, `iam:GenerateCredentialReport`

## Tech Stack

`AWS IAM` `AWS Organizations` `SCP` `MFA` `AWS CLI` `Python` `Bash`

---
*Based on real-world IAM hardening work at Accenture (2023–2026)*
