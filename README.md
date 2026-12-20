<div align="center">

<img src="./assets/azure-devops-banner.svg" alt="Ajay Kumar - Azure Cloud and DevOps Engineer" width="100%" />

### Hi, I'm Ajay Kumar 👋
### Azure Cloud & DevOps Engineer | Terraform | Platform Engineering | DevSecOps

**10 years in IT & infrastructure operations · 4+ years focused on Azure and DevOps**

Building secure, repeatable cloud infrastructure, automated delivery pipelines and reliable operations.

📍 Gurugram, India &nbsp; | &nbsp; 🌐 [Explore my repositories](https://github.com/ajaykumardevops274-eng?tab=repositories)

![Azure](https://img.shields.io/badge/Microsoft_Azure-0078D4?style=flat-square&logo=microsoftazure&logoColor=white)
![Terraform](https://img.shields.io/badge/Terraform-844FBA?style=flat-square&logo=terraform&logoColor=white)
![Azure DevOps](https://img.shields.io/badge/Azure_DevOps-0078D7?style=flat-square&logo=azuredevops&logoColor=white)
![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?style=flat-square&logo=kubernetes&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white)

</div>

---

## 👨‍💻 Professional Summary

I am an **Azure Cloud & DevOps Engineer** with a background spanning infrastructure operations, cloud automation and DevOps engineering. My experience includes production-support disciplines such as incident response, availability and troubleshooting, alongside Azure Infrastructure as Code and CI/CD delivery practices.

My engineering interests include **Terraform reusable modules, multi-environment deployments, Azure DevOps YAML pipelines, identity and access management, secure networking, Kubernetes, monitoring and DevSecOps automation**.

I focus on infrastructure that is **version-controlled, secure by design, observable and reproducible**.

## 🚀 Featured Engineering Projects

| Project | Engineering focus |
|:---|:---|
| 🏢 **[Azure Enterprise Secure Cloud Platform](https://github.com/ajaykumardevops274-eng/Terraform-Azure-Lab/tree/main/enterprise-secure-cloud-platform)** | Hub-spoke Terraform foundation, Key Vault private connectivity, Log Analytics, DevSecOps checks, hybrid network architecture and traffic-flow documentation. **Foundation + future-state blueprints.** |
| ☁️ **[Terraform Multi-Environment Infrastructure](https://github.com/ajaykumardevops274-eng/azure-terraform-multi-environment-infrastructure/tree/feature/terraform-multi-env)** | Azure Terraform multi-environment lab, modular infrastructure patterns and environment-specific configurations. |
| 🏗️ **[Azure Landing Zone Lab](https://github.com/ajaykumardevops274-eng/Terraform-landing-zone-17-08-2026)** | Landing zone and Azure infrastructure design exercises. |
| 🔁 **[Infrastructure Pipeline Lab](https://github.com/ajaykumardevops274-eng/New-infra-pipeline-23-08-26)** | Infrastructure pipeline experimentation and automation. |
| 🧩 **[Terraform Modules](https://github.com/ajaykumardevops274-eng/Terraform-Module)** | Reusable Terraform and Azure infrastructure learning examples. |
| ⚙️ **[GitHub Actions Learning](https://github.com/ajaykumardevops274-eng/Githubaction_Learning)** | CI workflow experiments and GitHub Actions practice. |

> **Portfolio transparency:** These repositories include hands-on labs, source-code implementations and architecture references. Features that are only planned are identified as such; production deployment or successful testing is not implied without evidence.

## 🛠️ Technical Expertise

| Domain | Tools & technologies |
|:---|:---|
| **Cloud platform** | Microsoft Azure, Resource Groups, VNets, NSGs, Azure RBAC, Entra ID |
| **Infrastructure as Code** | Terraform, HCL, modules, remote state, state locking, drift management |
| **CI/CD & GitOps practices** | Azure DevOps Pipelines, GitHub Actions, YAML, Git, PR policies, manual approvals |
| **Cloud networking** | Hub-spoke, Private Endpoint, Private DNS, UDR, Azure Firewall, Application Gateway, Load Balancer |
| **Containers** | Docker, Kubernetes, Azure Kubernetes Service (AKS), Helm, ACR |
| **DevSecOps** | Checkov, tfsec, Gitleaks, Trivy, SonarQube, OIDC workload identity federation |
| **Monitoring & reliability** | Azure Monitor, Log Analytics, Azure Monitor Agent, DCR, alerts, incident RCA |
| **Automation** | PowerShell, Bash, Terraform CLI, Azure CLI |

## 🏛️ Enterprise Cloud Architecture — Portfolio Reference

```mermaid
flowchart TD
    Dev[Developer / Pull Request] --> CI[CI: Format, Validate, Scan]
    CI --> Plan[Terraform Plan + Review]
    Plan --> Gate[Approval Gate]
    Gate --> Apply[Terraform Apply]
    Apply --> Hub[Azure Hub VNet]
    Hub --- App[Application Spoke]
    Hub --- Data[Data Spoke]
    App --> Workload[Application Workloads]
    Workload --> DB[(Private PostgreSQL - Planned)]
    Workload --> KV[Key Vault Private Endpoint]
    App -. Telemetry .-> Monitor[Azure Monitor / Log Analytics]
    Data -. Telemetry .-> Monitor
```

*Conceptual platform reference: not all illustrated services are currently deployed. See the [implementation status](https://github.com/ajaykumardevops274-eng/Terraform-Azure-Lab/blob/main/enterprise-secure-cloud-platform/docs/PROJECT-STATUS.md).*

## 🔐 How I Approach Secure Infrastructure Delivery

1. **Plan:** Translate application requirements into Azure networking, identity and resource designs.
2. **Build:** Define repeatable infrastructure using Terraform modules and environment-specific configuration.
3. **Validate:** Run formatting, validation, IaC security checks and secret scanning.
4. **Review:** Use pull requests, plan review and approval gates for controlled changes.
5. **Deploy:** Use least-privilege Azure identity, preferably OIDC federation rather than stored client secrets.
6. **Operate:** Monitor health and logs, investigate incidents and improve reliability through root-cause analysis.

## 📚 Current Engineering Roadmap

- [x] Azure Terraform foundation and hub-spoke reference architecture in source control
- [x] Documented network traffic flows, architecture decisions and security controls
- [x] Security workflow configuration for Terraform checks
- [ ] Validate the complete enterprise foundation against an Azure subscription
- [ ] Implement and test private application + PostgreSQL deployment
- [ ] Add end-to-end Azure Monitor, AMA, DCR and Sentinel scenarios
- [ ] Publish pipeline execution evidence, security reports and recovery tests

## 📊 GitHub Activity

<div align="center">

![GitHub Profile Summary](https://github-profile-summary-cards.vercel.app/api/cards/profile-details?username=ajaykumardevops274-eng&theme=github)

![Most Used Languages](https://github-profile-summary-cards.vercel.app/api/cards/most-commit-language?username=ajaykumardevops274-eng&theme=github)

</div>

<sub>Activity widgets are provided by third-party services and may be temporarily unavailable or incomplete.</sub>

---

<div align="center">

### Engineering mindset

**Automate what is repeatable · Secure what is critical · Monitor what matters · Document what you build**

[View Projects](https://github.com/ajaykumardevops274-eng?tab=repositories) · [Explore Enterprise Azure Platform](https://github.com/ajaykumardevops274-eng/Terraform-Azure-Lab/tree/main/enterprise-secure-cloud-platform)

</div>
