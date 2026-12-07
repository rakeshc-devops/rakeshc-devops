<div align="center">

<!-- Animated Waving Gradient Header -->
<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0A1120,50:00D2FF,100:A78BFA&height=220&section=header&text=Rakesh%20Chauhan&fontSize=56&fontColor=FFFFFF&fontAlignY=38&desc=DevOps%20%26%20DevSecOps%20Engineer%20%7C%20Azure%20Landing%20Zone%20Architect&descSize=18&descAlignY=62&font=Outfit&animation=twinkling" width="100%" />

<!-- Dual Animated Typing SVGs -->
<a href="https://github.com/rakeshc-devops">
  <img src="https://readme-typing-svg.demolab.com?font=Space+Grotesk&weight=700&size=24&duration=3000&pause=1000&color=00D2FF&center=true&vCenter=true&width=750&lines=DevOps+%26+DevSecOps+Engineer;Enterprise+Azure+Landing+Zone+Architect;Hub-Spoke+%26+Hybrid+Cloud+Network+Specialist" alt="Role Titles" />
</a>
<br/>
<a href="https://github.com/rakeshc-devops">
  <img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=500&size=16&duration=3500&pause=1000&color=A78BFA&center=true&vCenter=true&width=750&lines=Management+Groups+%7C+Hub-Spoke+Networking+%7C+3-Tier+Workloads;Azure+Front+Door+%7C+Application+Gateway+%7C+Entra+ID+IAM" alt="Architectural Focus" />
</a>

<br/><br/>

<!-- Executive Impact Metric Badges -->
![Landing Zones](https://img.shields.io/badge/Landing_Zones-5_Enterprise_Archetypes-00D2FF?style=for-the-badge&logo=microsoftazure&logoColor=white)
![Architecture](https://img.shields.io/badge/Topology-Hub_%26_Spoke_Hybrid-A78BFA?style=for-the-badge&logo=cloudflare&logoColor=white)
![Security](https://img.shields.io/badge/Zero_Trust-Entra_ID_%2B_Firewall-10B981?style=for-the-badge&logo=shield&logoColor=white)
![IaC](https://img.shields.io/badge/IaC-Terraform_Modular-7B42BC?style=for-the-badge&logo=terraform&logoColor=white)

<br/>

<!-- Quick Navigation Bar -->
**[🚀 Featured Projects](#-featured-enterprise-repositories--architecture-projects)** •
**[🏛️ Architectural Pillars](#-executive-summary--architectural-pillars)** •
**[📐 HLD Deep-Dive](#-1-landing-zone-archetypes--business-requirements)** •
**[🛠️ Tech Stack](#️-toolchain--technology-stack)** •
**[📊 GitHub Stats](#-live-github-analytics)**

<br/>

<!-- Contact & Profile Views Badges -->
[![Email](https://img.shields.io/badge/Email-rakeshchauhan974%40gmail.com-EA4335?style=flat-square&logo=gmail&logoColor=white)](mailto:rakeshchauhan974@gmail.com)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-rakesh--chauhan1983-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/rakesh-chauhan1983)
![Profile Views](https://komarev.com/ghpvc/?username=rakeshc-devops&color=00D2FF&style=flat-square&label=PROFILE+VIEWS)

</div>

<img src="https://capsule-render.vercel.app/api?type=rect&color=0:0A1120,50:00D2FF,100:A78BFA&height=3" width="100%" />

## 🚀 Featured Enterprise Repositories & Architecture Projects

<table width="100%">
  <tr>
    <td width="50%" valign="top">
      <h3>🏗️ <a href="https://github.com/rakeshc-devops/azure-landing-zone-iac">azure-landing-zone-iac</a></h3>
      <p><b>Modular Terraform IaC</b> implementing the full Enterprise Azure Landing Zone: <code>HumanaMG</code> hierarchy, <code>VirtualNetworkHub</code> (Firewall, Bastion, VPN Gateway), and 3-Tier Spoke VNets.</p>
      <code>Terraform</code> • <code>Hub-Spoke</code> • <code>3-Tier VNet</code>
    </td>
    <td width="50%" valign="top">
      <h3>🔐 <a href="https://github.com/rakeshc-devops/azure-devsecops-pipelines">azure-devsecops-pipelines</a></h3>
      <p><b>Multi-Stage DevSecOps CI/CD</b> templates enforcing <code>Validate</code>, <code>Security Scan</code>, <code>Cost Estimation</code>, <code>Apply</code>, and <code>Drift Detection</code> with pre-deployment IP overlap checks.</p>
      <code>GitHub Actions</code> • <code>Checkov</code> • <code>Infracost</code>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3>🗺️ <a href="https://github.com/rakeshc-devops/azure-landing-zone-blueprint">azure-landing-zone-blueprint</a></h3>
      <p><b>Architecture Blueprint & Runbooks</b> covering the 5 Landing Zone archetypes, IP address planning & overlap avoidance, wave planning, and pre-cutover validation scripts.</p>
      <code>HLD Blueprint</code> • <code>IP Planning</code> • <code>Python</code>
    </td>
    <td width="50%" valign="top">
      <h3>📊 <a href="https://github.com/rakeshc-devops/azure-finops-governance-automation">azure-finops-governance-automation</a></h3>
      <p><b>FinOps & Governance Automation</b> with Azure Policy tag enforcement, Entra ID RBAC auditing, Azure Monitor telemetry, and NonProd cost governance runbooks.</p>
      <code>PowerShell</code> • <code>Azure Policy</code> • <code>Azure Monitor</code>
    </td>
  </tr>
</table>

<img src="https://capsule-render.vercel.app/api?type=rect&color=0:0A1120,50:00D2FF,100:A78BFA&height=3" width="100%" />

## 🏛️ Executive Summary & Architectural Pillars

<table width="100%">
  <tr>
    <td width="50%" valign="top">
      <h3>1. Governance & Management Hierarchy</h3>
      <p>Structured Management Group design (<code>Tenant Root Group</code> -> <code>HumanaMG</code>) separating <b>PlatformMG</b> (Identity, Management, Connectivity) from <b>LandingZoneMG</b> (<code>NonProd</code> & <code>Prod</code>).</p>
    </td>
    <td width="50%" valign="top">
      <h3>2. Hub-Spoke & Hybrid Networking</h3>
      <p>Centralized <code>Virtual NetworkHub</code> housing <b>Azure Firewall</b>, <b>Azure Bastion</b>, and <b>VPN Gateway</b> connecting <code>OnPrem Network</code> to isolated <code>Dev</code>, <code>Test</code>, <code>QA</code>, and <code>Prod</code> Spokes.</p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3>3. 3-Tier App & Global Load Balancing</h3>
      <p>High-availability ingress via <b>Azure Front Door</b> -> <b>Application Gateway</b> -> <code>frontend</code>, <code>backend</code> (via <b>Internal Load Balancer</b>), and <code>database</code> subnets.</p>
    </td>
    <td width="50%" valign="top">
      <h3>4. IAM, Compliance & Observability</h3>
      <p>Centralized identity governance via <b>Entra ID</b> (Users & Groups), unified telemetry with <b>Azure Monitor</b>, and strict pre-networking IP planning to prevent CIDR overlap.</p>
    </td>
  </tr>
</table>

<img src="https://capsule-render.vercel.app/api?type=rect&color=0:0A1120,50:00D2FF,100:A78BFA&height=3" width="100%" />

## 📐 1. Landing Zone Archetypes & Business Requirements

Before provisioning any Landing Zone (On-Premises or Cloud), the architecture starts with **understanding business requirements** and selecting the appropriate Landing Zone archetype:

| # | Landing Zone Archetype | Core Pillars | Target Environment |
|---|---|---|---|
| **1** | **Monolithic Landing Zone** | Governance, Compliance, Backup, Security, Compute, Networking | On-Prem / Cloud |
| **2** | **Microservice Landing Zone** | Governance, Compliance, Backup, Security, Compute, Networking | Cloud |
| **3** | **Machine Learning Landing Zone** | Governance, Compliance, Backup, Security, Compute, Networking | Cloud |
| **4** | **Data Ops Landing Zone** | Governance, Compliance, Backup, Security, Compute, Networking | Cloud |
| **5** | **Agentic AI Landing Zone** | Governance, Compliance, Backup, Security, Compute, Networking | Cloud |

---

## 🏢 2. Management & Subscription Hierarchy Design

```mermaid
graph TD
    TRG["Tenant Root Group"] --> HMG["HumanaMG"]
    HMG --> PMG["PlatformMG"]
    HMG --> LZMG["LandingZoneMG"]

    PMG --> ID["Identity\n(Entra ID)"]
    PMG --> MGMT["Management\n(Azure Monitor)"]
    PMG --> CONN["Connectivity\n(Virtual NetworkHub)"]

    CONN --> FW["Azure Firewall"]
    CONN --> BAS["Azure Bastion"]
    CONN --> VPN["VPN Gateway"]

    LZMG --> NP["NonProd"]
    LZMG --> PR["Prod"]

    NP --> DEV["dev\n(Dev Spoke VNet)"]
    NP --> TST["tst\n(Test Spoke VNet)"]
    NP --> QA["qa\n(QASpokeVnet)"]
    PR --> P1["prod1\n(ProdVnet1)"]
    PR --> P2["prod2\n(ProdVnet2)"]
```

---

## 🌐 3. Hub-Spoke & Hybrid Networking Topology

### Pre-Networking Design Checklist
- [x] **IP Address Planning** — Allocate dedicated non-overlapping CIDR blocks per environment.
- [x] **Avoid IP Overlap** — Validate all Spoke VNets against `OnPrem Network` before VPN Gateway peering.
- [x] **Future Growth** — Reserve contiguous address space for additional Spokes and subnets.

```mermaid
flowchart LR
    ONPREM["OnPrem Network"] <-->|"VPN Gateway"| HUB["Virtual NetworkHub"]
    HUB <--> DEV["Dev Spoke VNet"]
    HUB <--> TST["Test Spoke VNet"]
    HUB <--> QA["QASpokeVnet"]
    HUB <--> P1["ProdVnet1"]
    HUB <--> P2["ProdVnet2"]
```

---

## 🛡️ 4. 3-Tier Application Architecture & Global Load Balancing

```mermaid
flowchart LR
    U["Users"] --> FD["Azure Front Door"]
    FD --> AGW1["Application Gateway\n(Region 1)"]
    FD --> AGW2["Application Gateway\n(Region 2)"]
    AGW1 --> FE1["frontend subnet"]
    FE1 --> ILB1["Internal Load Balancer"]
    ILB1 --> BE1["backend subnet"]
    BE1 --> DB1["database subnet"]
```

---

## 🔐 5. Identity, Access Management & Observability

- **Identity & Access Management (IAM):** Centralized authentication and RBAC via **Entra ID** (`Users` & `Groups`).
- **Observability:** Centralized logging, metrics, and alerting via **Azure Monitor** under `PlatformMG/Management`.

<img src="https://capsule-render.vercel.app/api?type=rect&color=0:0A1120,50:00D2FF,100:A78BFA&height=3" width="100%" />

## 🛠️ Toolchain & Technology Stack

| Domain | Technologies & Services |
|---|---|
| **Cloud & Landing Zone** | ![Azure](https://img.shields.io/badge/Microsoft_Azure-0078D4?style=flat-square&logo=microsoftazure&logoColor=white) ![Front Door](https://img.shields.io/badge/Azure_Front_Door-00D2FF?style=flat-square) ![App Gateway](https://img.shields.io/badge/Application_Gateway-0078D4?style=flat-square) |
| **Networking & Security** | ![Azure Firewall](https://img.shields.io/badge/Azure_Firewall-EF4444?style=flat-square) ![Azure Bastion](https://img.shields.io/badge/Azure_Bastion-10B981?style=flat-square) ![VPN Gateway](https://img.shields.io/badge/VPN_Gateway-A78BFA?style=flat-square) ![Entra ID](https://img.shields.io/badge/Entra_ID-0078D4?style=flat-square) |
| **IaC & DevSecOps** | ![Terraform](https://img.shields.io/badge/Terraform-7B42BC?style=flat-square&logo=terraform&logoColor=white) ![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white) ![PowerShell](https://img.shields.io/badge/PowerShell-5391FE?style=flat-square&logo=powershell&logoColor=white) ![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white) |
| **Observability** | ![Azure Monitor](https://img.shields.io/badge/Azure_Monitor-00D2FF?style=flat-square) |

<img src="https://capsule-render.vercel.app/api?type=rect&color=0:0A1120,50:00D2FF,100:A78BFA&height=3" width="100%" />

## 📊 Live GitHub Analytics

<div align="center">

[![trophy](https://github-profile-trophy.vercel.app/?username=rakeshc-devops&theme=tokyonight&no-frame=true&margin-w=10&row=1)](https://github.com/ryo-ma/github-profile-trophy)

<br/>

<img src="https://github-readme-stats.vercel.app/api?username=rakeshc-devops&show_icons=true&theme=tokyonight&bg_color=0A1120&hide_border=true&title_color=00D2FF&icon_color=A78BFA" height="165" />
<img src="https://github-readme-streak-stats.herokuapp.com/?user=rakeshc-devops&theme=tokyonight&background=0A1120&hide_border=true&ring=00D2FF&fire=A78BFA&currStreakLabel=00D2FF" height="165" />

<br/>

<img src="https://github-readme-stats.vercel.app/api/top-langs/?username=rakeshc-devops&layout=compact&theme=tokyonight&bg_color=0A1120&hide_border=true&title_color=00D2FF" height="165" />

<br/>

<img src="https://github-readme-activity-graph.vercel.app/graph?username=rakeshc-devops&theme=tokyo-night&bg_color=0A1120&color=00D2FF&line=A78BFA&point=FFFFFF&area=true&hide_border=true" width="100%" />

</div>

<!-- Waving Footer Banner -->
<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0A1120,50:00D2FF,100:A78BFA&height=120&section=footer" width="100%" />
