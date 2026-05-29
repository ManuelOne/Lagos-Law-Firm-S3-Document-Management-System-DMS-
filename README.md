# Lagos Law Firm S3 Document Management System (DMS)

## Overview

This project demonstrates the implementation of a secure AWS S3-based Document Management System (DMS) for a fictional law firm in Lagos.

The solution focuses on:

* Secure document storage
* Lifecycle management
* Regulatory compliance
* Temporary secure document sharing
* Cost optimization
* Access control best practices

---

# Architecture Overview

The architecture uses Amazon S3 as the primary storage backend for legal documents.

## Components

* **Amazon S3 Bucket**

  * Stores legal documents securely
  * Uses prefix-based organization to simulate folders

* **AWS IAM**

  * Provides authenticated administrative access
  * Used for AWS CLI configuration

* **AWS CLI**

  * Uploads files
  * Generates pre-signed URLs

* **Lifecycle Policies**

  * Automatically archive old files to Glacier storage classes
  * Expire records after regulatory retention periods

---

# Bucket Configuration

## Bucket Name

```text
lagos-lawfirm-docs-manuel
```

## Security Configuration

| Setting            | Value   |
| ------------------ | ------- |
| Versioning         | Enabled |
| Default Encryption | SSE-S3  |
| Public Access      | Blocked |
| IAM Access         | Enabled |

---

# Bucket Tags

| Key         | Value      |
| ----------- | ---------- |
| Project     | LawFirmDMS |
| Environment | Production |
| Owner       | Manuel     |

---

# Folder Structure

Amazon S3 does not use real folders. Prefixes are used to organize documents logically.

## Document Structure

```text
contracts/sample-contract.pdf
correspondence/client-letter.txt
filings/court-filing.pdf
```

## Purpose

| Prefix          | Description            |
| --------------- | ---------------------- |
| contracts/      | Legal contracts        |
| correspondence/ | Client communication   |
| filings/        | Court filing documents |

---

# Lifecycle Policy

## Rule Name

```text
LawFirmArchive
```

## Lifecycle Configuration

| Action                                   | Time                |
| ---------------------------------------- | ------------------- |
| Transition to Glacier Instant Retrieval  | 90 days             |
| Transition to Glacier Flexible Retrieval | 365 days            |
| Expire/Delete Objects                    | 2555 days (7 years) |

## Benefits

* Reduces long-term storage costs
* Maintains regulatory compliance
* Automates archival management

---

# AWS CLI Configuration

## Install AWS CLI

Download and install AWS CLI:

https://aws.amazon.com/cli/

## Configure AWS CLI

```bash
aws configure
```

Example configuration:

```text
AWS Access Key ID: ****************
AWS Secret Access Key: ****************
Default region name: us-east-1
Default output format: json
```

---

# Uploading Documents

## Upload Contract

```bash
aws s3 cp sample-contract.pdf s3://lagos-lawfirm-docs-manuel/contracts/sample-contract.pdf
```

## Upload Correspondence

```bash
aws s3 cp client-letter.txt s3://lagos-lawfirm-docs-manuel/correspondence/client-letter.txt
```

## Upload Court Filing

```bash
aws s3 cp court-filing.pdf s3://lagos-lawfirm-docs-manuel/filings/court-filing.pdf
```

---

# Pre-Signed URL Workflow

Pre-signed URLs allow temporary secure access to private S3 documents without making the bucket public.

## Generate a 1-Hour URL

```bash
aws s3 presign s3://lagos-lawfirm-docs-manuel/contracts/sample-contract.pdf --expires-in 3600
```

## Generate a 60-Second URL

```bash
aws s3 presign s3://lagos-lawfirm-docs-manuel/contracts/sample-contract.pdf --expires-in 60
```

## Workflow

1. Generate URL using AWS CLI
2. Share generated link
3. Recipient downloads file securely
4. URL expires automatically after configured duration

---

# Security Controls

## Enabled Security Features

* S3 Block Public Access
* Server-Side Encryption (SSE-S3)
* IAM Authentication
* Temporary Access via Pre-Signed URLs
* Object Versioning
* Lifecycle-based archival

## Security Benefits

* Prevents accidental public exposure
* Encrypts legal records at rest
* Limits unauthorized access
* Supports audit and compliance requirements

---

# Cost Estimate

## Estimated Monthly Cost (Small Law Firm Usage)

| Service                    | Estimated Cost |
| -------------------------- | -------------- |
| S3 Standard Storage        | Low            |
| Glacier Instant Retrieval  | Very Low       |
| Glacier Flexible Retrieval | Minimal        |
| Requests & Data Transfer   | Minimal        |

## Cost Optimization Strategies

* Lifecycle transitions reduce storage costs
* Glacier storage minimizes archival expenses
* Expiration policies remove outdated records automatically

---

# Screenshots

## S3 Bucket Configuration

<img width="1915" height="956" alt="Screenshot 2026-05-29 173646" src="https://github.com/user-attachments/assets/ee2b0f32-7b36-47d3-9542-3158b541373e" />

## Folder Structure

<img width="1910" height="951" alt="Screenshot 2026-05-29 174722" src="https://github.com/user-attachments/assets/72d7acef-402a-4633-8309-74c2eb02a115" />

## Lifecycle Rule

<img width="1914" height="959" alt="Screenshot 2026-05-29 175631" src="https://github.com/user-attachments/assets/63fd267a-0d36-4797-a14c-e22c781545c1" />

## Pre-Signed URL Generation

<img width="1465" height="440" alt="Screenshot 2026-05-29 185250" src="https://github.com/user-attachments/assets/f315a619-d3d6-4c22-8900-94014a0dd6d2" />


## Successful Document Access

<img width="1908" height="958" alt="Screenshot 2026-05-29 184056" src="https://github.com/user-attachments/assets/3a77f3d0-f0b7-4584-9cbd-9c7f4f372c6b" />


## Expired URL Error

<img width="1672" height="355" alt="Screenshot 2026-05-29 184238" src="https://github.com/user-attachments/assets/5f83f4e0-48b0-4b7e-a616-f05dac800c42" />

---

# GitHub Repository Setup

## Initialize Git Repository

```bash
git init
```

## Add README

```bash
git add README.md
git commit -m "Initial commit"
```

## Push to GitHub

```bash
git remote add origin https://github.com/YOUR_USERNAME/lagos-lawfirm-s3-dms.git
git branch -M main
git push -u origin main
```

---

# Conclusion

This project demonstrates how AWS S3 can be used to build a secure, compliant, and cost-effective legal document management solution using:

* Amazon S3
* IAM
* AWS CLI
* Lifecycle Policies
* Glacier Archival
* Pre-Signed URLs

The implementation follows cloud security best practices suitable for legal and regulatory environments.
