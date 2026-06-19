# 🔐 AWS Security Hardening

Scripts and Terraform configurations to enable and configure AWS security services — GuardDuty, Security Hub, IAM Access Analyzer, Inspector, and Secrets Manager.

## 🛡️ Security Services Covered

| Service | Purpose |
|---|---|
| **GuardDuty** | Threat detection — malicious activity, unauthorized access |
| **Security Hub** | Central security findings dashboard |
| **IAM Access Analyzer** | Detect overly permissive IAM policies |
| **Inspector** | EC2 vulnerability scanning |
| **Secrets Manager** | Secure secrets storage — no hardcoded credentials |

## 📁 Folder Structure
```
aws-security-hardening/
├── guardduty/
│   ├── enable-guardduty.sh           # Enable GuardDuty via AWS CLI
│   └── create-suppression-rule.sh    # Suppress known false positives
├── security-hub/
│   └── enable-security-hub.sh        # Enable Security Hub + standards
├── iam-access-analyzer/
│   └── enable-analyzer.sh            # Enable IAM Access Analyzer
├── inspector/
│   └── enable-inspector.sh           # Enable Inspector v2
├── secrets-manager/
│   └── rotate-iam-keys.sh            # Zero-downtime IAM key rotation
└── terraform/
    └── security-services/
        ├── main.tf
        ├── variables.tf
        └── outputs.tf
```

## 🚀 Quick Start

### Enable GuardDuty
```bash
# Enable GuardDuty in a region
aws guardduty create-detector \
  --enable \
  --finding-publishing-frequency FIFTEEN_MINUTES \
  --region us-east-2

# Create suppression rule for known false positives
bash guardduty/create-suppression-rule.sh
```

### Zero-Downtime IAM Key Rotation
```bash
# Rotate IAM user access keys without downtime
bash secrets-manager/rotate-iam-keys.sh \
  --username my-app-user \
  --secret-name /myapp/iam-key
```

### Enable All Services via Terraform
```bash
cd terraform/security-services
terraform init
terraform apply
```

## 🔑 IAM Key Rotation — Zero Downtime Strategy
```
Step 1: Create new access key (while old key still active)
Step 2: Update application/secret with new key
Step 3: Test application with new key
Step 4: Deactivate old key
Step 5: Monitor for 24 hours
Step 6: Delete old key
```

## ✅ Checklist Applied
- [x] GuardDuty enabled — all regions
- [x] IAM Access Analyzer enabled
- [x] Root account MFA enforced
- [x] No root account access keys
- [x] EC2 instances patched to latest kernel
- [x] SSH port 22 closed — SSM Session Manager used
- [ ] Security Hub — in progress
- [ ] Inspector — in progress
- [ ] Secrets Manager for all app credentials — in progress

## 🛠️ Tech Stack
![AWS](https://img.shields.io/badge/AWS-%23FF9900.svg?style=flat&logo=amazon-aws&logoColor=white)
![Terraform](https://img.shields.io/badge/Terraform-%235835CC.svg?style=flat&logo=terraform&logoColor=white)
![Bash](https://img.shields.io/badge/Bash-%23121011.svg?style=flat&logo=gnu-bash&logoColor=white)

## 👤 Author
**Ranjeet Singh** — DevOps & Cloud Engineer | AWS SAA-C03  
[LinkedIn](https://linkedin.com/in/ranjeet-singh-indore) | [GitHub](https://github.com/rsingh7089)
