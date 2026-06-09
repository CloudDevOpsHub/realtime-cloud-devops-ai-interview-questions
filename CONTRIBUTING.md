# Contributing to Realtime Cloud + DevOps + AI Interview Questions 🤝

Every question you add helps thousands of engineers land high-paying Cloud + DevOps roles. **You get credited on the live site.**

## ⚡ Quick Steps

```bash
# 1. Fork & clone
git clone https://github.com/YOUR-USERNAME/realtime-cloud-devops-ai-interview-questions
cd realtime-cloud-devops-ai-interview-questions

# 2. Create branch
git checkout -b add/aws-s3-versioning-question

# 3. Add your JSON file in the right folder
# questions/aws/s3-versioning.json

# 4. Commit and push
git add .
git commit -m "feat: add AWS S3 versioning interview question"
git push origin add/aws-s3-versioning-question

# 5. Open a Pull Request on GitHub
```

## 📝 Question JSON Template

```json
{
  "id": "aws-s3-001",
  "topic": "aws",
  "subtopic": "S3",
  "difficulty": "medium",
  "experience": "2-4 years",
  "question": "What is the difference between S3 Versioning and S3 Replication?",
  "short_answer": "Versioning keeps multiple versions of the same object in one bucket. Replication copies objects to another bucket (same or cross-region) automatically.",
  "full_answer": "S3 Versioning maintains a complete history of every object change within a single bucket. When you enable versioning, every PUT, DELETE, and overwrite creates a new version rather than replacing the object. This protects against accidental deletion — a delete just adds a delete marker, old versions are still there.\n\nS3 Replication (CRR = Cross-Region Replication, SRR = Same-Region Replication) automatically copies objects from a source bucket to a destination bucket. It is used for disaster recovery, latency optimization, and compliance requirements (data residency).\n\nKey differences:\n- Versioning = history within one bucket\n- Replication = copy across buckets/regions\n- Versioning must be enabled for Replication to work\n- Replication does NOT copy existing objects retroactively",
  "key_points": [
    "Versioning = history in same bucket, protects against accidental delete",
    "Replication = async copy to another bucket (CRR or SRR)",
    "Versioning must be ON for replication to work",
    "Replication does NOT copy existing objects — only new ones after config"
  ],
  "code_example": "# Enable versioning\naws s3api put-bucket-versioning \\\n  --bucket my-bucket \\\n  --versioning-configuration Status=Enabled\n\n# List object versions\naws s3api list-object-versions --bucket my-bucket",
  "real_world_use": "At e-commerce companies like Flipkart, S3 versioning is used for user-uploaded product images so that accidental overwrites don't break the product catalog. CRR is used to replicate to another region for DR.",
  "tags": ["aws", "s3", "storage", "disaster-recovery"],
  "difficulty_reason": "Candidates often confuse these two features in architecture discussions",
  "contributor": "your-github-username",
  "date_added": "2025-06-09",
  "github_url": "https://github.com/clouddevopshub/realtime-cloud-devops-ai-interview-questions/blob/main/questions/aws/s3-versioning-vs-replication.json"
}
```

## ✅ Quality Standards

| Rule | Details |
|------|---------|
| ✅ Real interview question | Must be a question actually asked in interviews |
| ✅ Practical answer | Include real-world context, not just definitions |
| ✅ Code example | Add CLI/config/code wherever applicable |
| ✅ Your GitHub username | You get credited on community.clouddevopshub.com |
| ❌ No duplicates | Search existing questions before adding |
| ❌ No theory-only | Must connect to real usage |
| ❌ No hallucinated answers | Everything must be technically accurate |

## 🏷️ Difficulty Guide

| Level | Target | Examples |
|-------|--------|---------|
| `easy` | 0–1 yr | What is EC2? What is a Pod? |
| `medium` | 2–4 yr | IAM roles vs users, StatefulSet vs Deployment |
| `hard` | 5+ yr | Design HA architecture, Kubernetes scheduler internals |

## 📌 Accepted Topics

`aws` `gcp` `azure` `multi-cloud` `kubernetes` `terraform` `docker` `linux` `cicd` `security` `devops-tools` `ai-for-devops` `networking` `observability` `system-design` `devsecops` `aiops`
