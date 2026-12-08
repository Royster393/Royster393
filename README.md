<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0F172A,100:38BDF8&height=210&section=header&text=Joel%20Roy&fontSize=52&fontColor=ffffff&animation=fadeIn&fontAlignY=38&desc=Security%20Operations%20%26%20Infrastructure&descSize=18&descAlignY=58" alt="Joel Roy banner" />

<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=22&pause=1200&color=38BDF8&center=true&vCenter=true&repeat=true&width=800&lines=Wazuh+SIEM+%E2%80%A2+Ansible+Automation+%E2%80%A2+Linux;Building+Self-Healing+Labs+%26+Data+Pipelines;Detect.+Automate.+Repeat." alt="Wazuh SIEM, Ansible Automation, Linux" />

<br><br>

[![Portfolio](https://img.shields.io/badge/Portfolio-royster.ca-0F172A?style=for-the-badge&logo=google-chrome&logoColor=38BDF8)](https://royster.ca)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0F172A?style=for-the-badge&logo=linkedin&logoColor=38BDF8)](https://www.linkedin.com/in/joelroy393/)
[![Location](https://img.shields.io/badge/Windsor,_ON-Canada-0F172A?style=for-the-badge&logo=googlemaps&logoColor=38BDF8)](https://royster.ca)
![Status](https://img.shields.io/badge/Status-Open_to_work-22C55E?style=for-the-badge&labelColor=0F172A)

<sub>**Open to:** IT Support · Security Operations · Data Analytics · Technical Sales</sub>

</div>

<br>

## 👋 About

I'm a Computer Science graduate (B.Sc., Applied IT minor, University of Windsor) who likes building security tooling that **deploys itself, monitors itself, and fixes itself**. I work across the stack: SIEM engineering, infrastructure automation, home-lab detection engineering, and data analytics.

```yaml
name:      Joel Roy
handle:    royster393
location:  Windsor, Ontario, Canada
education: B.Sc. Computer Science, minor in Applied IT (University of Windsor, 2026)
focus:
  - Security operations and SIEM engineering
  - Infrastructure as code
  - Detection and response in home-lab environments
  - Data pipelines and analytics
daily_driver: Linux
open_to: [IT Support, Security Operations, Data Analytics, Technical Sales]
```

<br>

## 🔭 What I work on

| | |
|:---|:---|
| 🛡️ **Security operations** | Deploying and automating **Wazuh SIEM**, tuning detections, ingesting IOC feeds, and running **OpenSearch** log pipelines |
| ⚙️ **Infrastructure as code** | Reproducible **Ansible** playbooks and Docker Compose stacks instead of one-off server tweaks |
| 🧪 **Home lab** | Nested virtualization (**Proxmox VE** inside **Hyper-V**), attacker and defender machines, and automated active-response firewalls |
| 📊 **Data & analytics** | ETL, SQL star-schema modeling, ML classification, and **Power BI** dashboards |
| 🚩 **CTFs** | Sharpening fundamentals in web, forensics, and general security challenges |

<br>

## 🧰 Tech stack

<div align="center">

| | |
|:---:|:---|
| **Security** | ![Wazuh](https://img.shields.io/badge/Wazuh-005571?style=flat-square&logo=elastic&logoColor=white) ![OpenSearch](https://img.shields.io/badge/OpenSearch-005EB8?style=flat-square&logo=opensearch&logoColor=white) ![Wireshark](https://img.shields.io/badge/Wireshark-1679A7?style=flat-square&logo=wireshark&logoColor=white) |
| **Infrastructure** | ![Ansible](https://img.shields.io/badge/Ansible-EE0000?style=flat-square&logo=ansible&logoColor=white) ![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white) ![Proxmox](https://img.shields.io/badge/Proxmox_VE-E57000?style=flat-square&logo=proxmox&logoColor=white) ![Hyper-V](https://img.shields.io/badge/Hyper--V-0078D4?style=flat-square&logo=microsoft&logoColor=white) ![Tailscale](https://img.shields.io/badge/Tailscale-242424?style=flat-square&logo=tailscale&logoColor=white) ![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black) |
| **Scripting** | ![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white) ![Bash](https://img.shields.io/badge/Bash-4EAA25?style=flat-square&logo=gnubash&logoColor=white) ![PowerShell](https://img.shields.io/badge/PowerShell-5391FE?style=flat-square&logo=powershell&logoColor=white) ![Java](https://img.shields.io/badge/Java-ED8B00?style=flat-square&logo=openjdk&logoColor=white) |
| **Data** | ![SQL Server](https://img.shields.io/badge/SQL_Server-CC2927?style=flat-square&logo=microsoftsqlserver&logoColor=white) ![Power BI](https://img.shields.io/badge/Power_BI-F2C811?style=flat-square&logo=powerbi&logoColor=black) ![Scikit-Learn](https://img.shields.io/badge/Scikit--Learn-F7931E?style=flat-square&logo=scikitlearn&logoColor=white) |

</div>

<br>

## 🚀 Featured projects

### 🛡️ Automated Wazuh SIEM Factory

Turns a bare Linux host into a working Wazuh SIEM from a single playbook run, so every deployment comes out the same.

- Docker Compose based Wazuh stack with a head node and worker nodes
- Cached artifacts served over the LAN, so repeat installs are fast and consistent
- Automated agent enrollment and SSH key distribution
- OpenSearch index pattern setup and IOC feed ingestion
- Designed to be re-run safely: rebuild a node from scratch instead of repairing it by hand

```mermaid
flowchart LR
    A[Ansible playbook] --> B[Head node]
    A --> C[Worker nodes]
    B --> D[Wazuh manager + OpenSearch]
    C --> D
    E[Agents] -->|enroll + logs| D
    F[IOC feeds] --> D
    D --> G[Dashboards + alerts]
```

`Ansible` `Wazuh` `OpenSearch` `Docker` `Bash`

<br>

### 🔁 Self-Healing vSOC Lab

A virtual Security Operations Center that detects hostile activity and responds on its own.

- **Proxmox VE running inside Hyper-V** (nested virtualization) to host the whole lab on one machine
- "Attack & Defend" setup: attacker machines generate activity, Wazuh detects it
- **Active response** blocks offenders at the firewall automatically, with no manual step
- **Tailscale** for secure remote access to the lab

```mermaid
flowchart LR
    X[Attacker VM] -->|attack traffic| Y[Target VMs]
    Y -->|logs| W[Wazuh SIEM]
    W -->|rule match| R[Active response]
    R -->|block| FW[Firewall]
    FW -.->|stops| X
```

`Proxmox` `Hyper-V` `Wazuh` `Tailscale`

<br>

### 📈 Credit Risk & Stress Testing Pipeline

An end-to-end analytics project that goes from raw data to a decision-ready dashboard.

- **ETL** pipeline in Python to clean and prepare the data
- **Random Forest** classification for credit risk
- **SQL star schema** modeling for fast, clean reporting
- **Stress testing** scenarios to see how risk shifts under adverse conditions
- **Power BI** dashboards for the final view

`Python` `Scikit-Learn` `SQL` `Power BI`

<br>

## 📬 Let's connect

<div align="center">

I'm actively looking for my next role. If you're hiring for IT support, SOC or security operations, data analytics, or technical sales, I'd love to talk.

[![Portfolio](https://img.shields.io/badge/Visit-royster.ca-38BDF8?style=for-the-badge&logo=google-chrome&logoColor=0F172A)](https://royster.ca)
[![LinkedIn](https://img.shields.io/badge/Message_me_on-LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/joelroy393/)

</div>

<br>

## 📊 GitHub stats

<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://github-readme-stats.vercel.app/api?username=Royster393&show_icons=true&theme=tokyonight&hide_border=true&bg_color=0D1117">
  <source media="(prefers-color-scheme: light)" srcset="https://github-readme-stats.vercel.app/api?username=Royster393&show_icons=true&theme=default&hide_border=true">
  <img height="165" src="https://github-readme-stats.vercel.app/api?username=Royster393&show_icons=true&theme=tokyonight&hide_border=true&bg_color=0D1117" alt="GitHub stats" />
</picture>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://github-readme-stats.vercel.app/api/top-langs/?username=Royster393&layout=compact&theme=tokyonight&hide_border=true&bg_color=0D1117">
  <source media="(prefers-color-scheme: light)" srcset="https://github-readme-stats.vercel.app/api/top-langs/?username=Royster393&layout=compact&theme=default&hide_border=true">
  <img height="165" src="https://github-readme-stats.vercel.app/api/top-langs/?username=Royster393&layout=compact&theme=tokyonight&hide_border=true&bg_color=0D1117" alt="Top languages" />
</picture>

<br>

<img src="https://github-readme-activity-graph.vercel.app/graph?username=Royster393&bg_color=0D1117&color=38BDF8&line=38BDF8&point=FFFFFF&area=true&area_color=38BDF8&hide_border=true" alt="Contribution activity graph" />

</div>

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:38BDF8,100:0F172A&height=120&section=footer" alt="" width="100%" />
