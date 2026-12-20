# Ajay Kumar | Azure Cloud & DevOps Engineer

**Azure • Terraform • CI/CD • Kubernetes • DevSecOps**

Cloud and DevOps engineer with a background in infrastructure operations, automation, and Azure platform engineering. I focus on repeatable infrastructure, secure delivery pipelines, and operational reliability.

📍 Gurugram, India · [GitHub repositories](https://github.com/ajaykumardevops274-eng?tab=repositories)

## Engineering focus

- **Infrastructure as Code:** Terraform modules, environment separation, Azure Storage remote state, drift detection
- **Delivery automation:** Azure DevOps YAML, validation and plan/apply workflows, approvals, branch policies
- **Azure architecture:** VNets, subnets, NSGs, hub-and-spoke patterns, private connectivity, identity and RBAC
- **DevSecOps:** Checkov, tfsec, Gitleaks, Trivy, least-privilege authentication
- **Containers and operations:** Docker, AKS, Helm, Azure Monitor, Log Analytics and incident troubleshooting

## Featured repositories

| Project | What to explore |
| --- | --- |
| [Terraform Multi-Environment Infrastructure](https://github.com/ajaykumardevops274-eng/azure-terraform-multi-environment-infrastructure) | Terraform infrastructure and environment-specific deployment patterns; inspect the repository's feature branch for current lab work |
| [Terraform Modules](https://github.com/ajaykumardevops274-eng/Terraform-Module) | Resource group, networking and storage exercises; reusable IaC foundations |
| [Azure Terraform Lab](https://github.com/ajaykumardevops274-eng/Terraform-Azure-Lab) | Hands-on Azure infrastructure experiments |
| [Azure Landing Zone Lab](https://github.com/ajaykumardevops274-eng/Terraform-landing-zone-17-08-2026) | Landing-zone infrastructure learning and architecture documentation |
| [Infrastructure Pipeline Lab](https://github.com/ajaykumardevops274-eng/New-infra-pipeline-23-08-26) | Pipeline experimentation and automation |
| [GitHub Actions Learning](https://github.com/ajaykumardevops274-eng/Githubaction_Learning) | GitHub Actions learning exercises |

> **Portfolio note:** These repositories include hands-on labs and learning projects. Documentation distinguishes implemented code from proposed enterprise improvements; deployment success and production use should be verified independently.

## Reference architecture: secure Terraform delivery

```text
Developer -> Feature Branch -> Pull Request
                              |
                        Format / Validate
                              |
                      IaC / Secret Scans
                              |
                         Terraform Plan
                              |
                     Review + Approval
                              |
                     Terraform Apply
                              |
                  Azure Resources + State
```

**Recommended controls:** OIDC workload identity federation, least-privilege RBAC, separate state per environment, secure secret storage, and manual production approval.

## Skills

| Area | Technologies |
| --- | --- |
| Cloud | Microsoft Azure, Azure Networking, Entra ID, RBAC |
| IaC | Terraform, HCL, reusable modules, remote backend |
| CI/CD | Azure DevOps, GitHub Actions, Git |
| Containers | Docker, Kubernetes, AKS, Helm |
| Security | Checkov, tfsec, Gitleaks, Trivy, SonarQube |
| Observability | Azure Monitor, Log Analytics, AMA, DCR |
| Scripting | PowerShell, Bash |

## What I'm building next

1. Production-style Terraform multi-environment reference architecture with isolated state and CI checks.
2. Azure DevOps pipeline reference with OIDC authentication, scanning, saved plans, and deployment approvals.
3. AKS reference deployment with Helm, health probes, and container scanning.
4. Monitoring reference with Azure Monitor, Log Analytics, DCR and alerting.

I value clear READMEs, reproducible examples, safe defaults, and honest documentation of what has actually been tested.

---
**Build securely. Automate reliably. Document clearly.**
