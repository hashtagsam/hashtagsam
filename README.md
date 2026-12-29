## Hi there 👋

# Welcome to My GitHub Profile!

Hi there! I'm Samson Ugochukwu Egbuchulam, also known as hashtagsam on GitHub. DevOps / Platform Engineer based in the UK, focused on secure, automated and cost-aware cloud platforms.
I build infrastructure the way I'd want to inherit it: as code, tested, policy-checked, and documented.

## Toolbox

- **Cloud:** AWS · Google Cloud
- **IaC & config:** Terraform · Helm
- **Containers:** Docker · Kubernetes · Karpenter · Kyverno
- **CI/CD & GitOps:** GitHub Actions (OIDC) · Argo CD
- **Security:** Sigstore / Cosign · Trivy · Semgrep · Checkov · OPA / conftest · gitleaks
- **Observability:** Prometheus · Grafana · OpenCost

    
## 🌱 **Currently Learning**: 
  - DevSecOps, OpenShift, CKA
  - I'm constantly expanding my knowledge in cloud technologies and machine learning frameworks.
- 👯 **Collaboration Interests**: 
  - Currently collaborating (freelance) on an ML project to deploy a machine-learning model for image segmentation.
- 💬 **Expertise Areas**: 
  - Solutions Architect
  - DevOps
  - Machine Learning
  - TensorFlow Framework
- 📫 **How to Reach Me**: 
  - **Email**: [samson.egbuchulam@gmail.com](mailto:samson.egbuchulam@gmail.com)
  - **LinkedIn**: [Samson Egbuchulam](https://www.linkedin.com/in/samson-egbuchulam)
- ⚡ **Fun Fact**: 
  - I am a recording gospel artist.

## What I care about

- **Secure by default:** no long-lived credentials, least privilege, guardrails as code
- **Proving controls work:** every guardrail tested by trying to break it
- **Cost awareness:** measuring what infrastructure really costs, and reducing it
- **Clear documentation:** READMEs and write-ups that explain the *why*, not just the *how*

## Sample Projects
### Project 1: Cost Optimization using Karpenter
- **Description**: Built a Spot-first, auto-scaling AWS EKS cluster that cut compute cost by 50–75% compared with a static node group, using Terraform, approval-gated keyless CI/CD and policy guardrails.
- **Technologies**: AWS (EKS, VPC, IAM, KMS, S3), Terraform, Karpenter, Kyverno, Helm, Prometheus, Grafana, OpenCost, GitHub Actions (OIDC), Bottlerocket
- **Repository**: [cost-opt-karpenter](https://github.com/hashtagsam/cost-optimization-with-karpenter)
- **Project writeup**: [Full Project Description](https://github.com/hashtagsam/cost-optimization-with-karpenter/blob/8d77f18e4796adce0bfa3073d1b0042533aecfcc/docs/PROJECT-WRITEUP%20(1).md)

### Project 2: Secure Supply Chain
- **Description**: Built a hardened CI/CD pipeline that tests, scans, signs and attests container images (SBOM and SLSA provenance) using keyless Sigstore signing, and a Kubernetes admission policy that only runs images signed by that pipeline on main.
- **Technologies**: GitHub Actions (OIDC, artifact attestations, rulesets, Dependabot), Docker, Python, Semgrep, Trivy, Syft (CycloneDX SBOM), Sigstore (Cosign, Fulcio, Rekor), SLSA, Amazon ECR, AWS IAM, Terraform, Kubernetes (kind), Kyverno, Helm, gitleaks
- **Repository**: [secure-supply-chain](https://github.com/hashtagsam/secure-supply-chain)
  
### Project 3: Deploying AWS Landing Zone using Terraform
- **Description**: Built a governed multi-account AWS foundation in Terraform, with OUs and service control policy guardrails, centralised tamper-resistant logging, organisation-wide threat detection and compliance from a delegated security account, SSO with short-lived access, and an OIDC-based CI/CD pipeline with policy-as-code checks and drift detection.
- **Technologies**:AWS Organizations, Service Control Policies, IAM Identity Center, CloudTrail, S3, KMS, GuardDuty, Security Hub, AWS Config, AWS Budgets, Cost Anomaly Detection, Terraform, GitHub Actions (OIDC), OPA/conftest (Rego), Checkov, TFLint
- **Repository**: [aws-landing-zone](https://github.com/hashtagsam/aws-landing-zone).

### Project 4: Containerizing an Application Using Docker and Vagrant VMs
- **Description**: Containerizing a Java application using Docker Compose.
- **Technologies**: Docker, Vagrant, MySQL, RabbitMQ, Memcached, Nginx.
- **Repository**: [vprofile-project](https://github.com/hashtagsam/vprofile-project/tree/containers).
  

## Education
**Formal:**
- MSc. Data Science with Artificial Intelligence (Distinction) - Univ. of Exeter, UK.
- Masters in Business Administration (3.75/4.0) - Univ. of the People, USA
- BSc. Electrical & Electronics Engineering - Madonna University, Nigeria

**Certifications:**
> [AWS Certified Solutions Architect](https://www.credly.com/badges/bb493e24-af13-4d6b-ab53-0fef42fb1552/linked_in_profile) (June 2024)
> GCP


