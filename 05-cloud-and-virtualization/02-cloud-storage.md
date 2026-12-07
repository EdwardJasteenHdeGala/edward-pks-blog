# 02 · Cloud Storage

> **Module:** `05-cloud-and-virtualization/02-cloud-storage.md`
> **Series:** Cloud & Virtualization → Cloud Storage

---

## Overview

Cloud storage enables on-demand access to scalable, managed storage resources over the internet, eliminating the need for on-premise hardware maintenance.

---

## Types of Cloud Storage

### 1. Object Storage

Stores data as **objects** (files + metadata + unique ID) in a flat namespace. Highly scalable and ideal for unstructured data.

| Provider | Service |
|----------|---------|
| Amazon Web Services | **S3** (Simple Storage Service) |
| Google Cloud | **Cloud Storage** |
| Microsoft Azure | **Blob Storage** |
| MinIO | Open-source S3-compatible |

**Security Concern:** **Misconfigured S3 buckets** are one of the most common cloud data exposure vectors.

```bash
# Check if an S3 bucket is publicly accessible (AWS CLI)
aws s3 ls s3://bucket-name --no-sign-request

# List bucket ACLs
aws s3api get-bucket-acl --bucket bucket-name
```

### 2. Block Storage

Presents storage as raw volumes to be formatted and mounted by VMs — similar to a physical hard drive.

| Provider | Service |
|----------|---------|
| AWS | **EBS** (Elastic Block Store) |
| Azure | **Managed Disks** |
| GCP | **Persistent Disk** |

### 3. File Storage (NAS-like)

Shared file system accessible by multiple clients simultaneously via NFS or SMB protocols.

| Provider | Service |
|----------|---------|
| AWS | **EFS** (Elastic File System) |
| Azure | **Azure Files** |
| GCP | **Filestore** |

---

## File Synchronization

File sync services keep data **consistent across multiple devices** linked to a single cloud account.

| Service | Provider | Notes |
|---------|---------|-------|
| **OneDrive** | Microsoft | Integrated with Windows, Microsoft 365 |
| **Dropbox** | Dropbox Inc. | Cross-platform, widely used |
| **Google Drive** | Google | Tightly integrated with Google Workspace |
| **iCloud Drive** | Apple | macOS/iOS ecosystem |
| **Box** | Box Inc. | Enterprise-focused with compliance features |

### Security Considerations

- **End-to-End Encryption:** Most sync services encrypt in transit and at rest, but hold the keys — provider can access data
- **Zero-Knowledge Encryption:** Services like Tresorit encrypt before upload — provider cannot read files
- **Ransomware Risk:** Sync services may propagate ransomware-encrypted files to all devices before detected

---

## Content Delivery Networks (CDNs)

A **CDN** is a globally distributed network of servers that **cache and deliver content** from locations geographically close to the end user, reducing latency.

```
Origin Server (US East)
     │
     ├── CDN PoP (London)    ← UK user served from here
     ├── CDN PoP (Tokyo)     ← Japan user served from here
     ├── CDN PoP (Sydney)    ← Australian user served from here
     └── CDN PoP (São Paulo) ← Brazil user served from here
```

### How CDNs Work

1. First request: CDN **fetches** from origin server and **caches** locally
2. Subsequent requests: CDN serves from **cache** (no origin request)
3. Cache expires (TTL) → CDN re-fetches updated content

### CDN Providers

| Provider | Notable Feature |
|----------|----------------|
| **Cloudflare** | Free tier + DDoS protection + WAF |
| **AWS CloudFront** | Tightly integrated with AWS services |
| **Akamai** | Largest global CDN; enterprise-grade |
| **Fastly** | Real-time cache purging; developer-friendly |
| **Google Cloud CDN** | Integrated with Google's global network |

### CDN Security Features

| Feature | Description |
|---------|-------------|
| **DDoS Mitigation** | Absorbs volumetric attacks across distributed PoPs |
| **WAF** | Web Application Firewall at the edge |
| **Bot Management** | Identifies and blocks malicious bots |
| **TLS Termination** | Handles HTTPS at the edge, offloading origin |
| **IP Rate Limiting** | Throttle requests per source IP |
| **Cache Poisoning** | Risk: attackers inject malicious content into CDN cache |

---

## Cloud Storage Security Best Practices

| Practice | Description |
|----------|-------------|
| **Disable Public Access** | S3 Block Public Access settings; never expose buckets publicly unless required |
| **Encrypt at Rest** | Enable server-side encryption (SSE-S3, SSE-KMS) |
| **Encrypt in Transit** | Enforce TLS for all storage API calls |
| **Enable Versioning** | Recover from accidental deletion or ransomware |
| **Enable Logging** | S3 server access logs + CloudTrail for audit |
| **MFA Delete** | Require MFA to delete objects or disable versioning |
| **Least Privilege IAM** | Restrict bucket access to only the required principals |
| **Regular Audits** | Use AWS Config, Security Hub, or cloud posture tools |

---

## Famous Cloud Storage Breaches

| Year | Incident | Cause |
|------|----------|-------|
| 2019 | Capital One (AWS) | Misconfigured WAF + overprivileged IAM role |
| 2020 | Twitter (GCP/internal) | Social engineering of admin accounts |
| 2021 | Microsoft Exchange (Azure) | 0-day + exposed storage SAS tokens |
| 2022 | Samsung (AWS) | Exposed S3 buckets containing source code |

---

## 🔗 External References

1. [AWS S3 Security Best Practices](https://docs.aws.amazon.com/AmazonS3/latest/userguide/security-best-practices.html)
2. [OWASP Cloud Security](https://owasp.org/www-project-cloud-security/)
3. [Cloudflare Learning – CDN](https://www.cloudflare.com/learning/cdn/what-is-a-cdn/)

---

*← [01 · Hypervisors](./01-hypervisors.md) | Next: [03 · Deployment Models →](./03-deployment-models.md)*
