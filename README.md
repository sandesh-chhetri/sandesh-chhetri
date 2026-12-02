<div align="center">
  <img src="./banner.svg" width="100%" alt="Sandesh Chhetri - Cloud & Networking Banner" />
</div>

<br/>

<div align="center">
  <a href="https://linkedin.com/in/chhetrisandesh">
    <img src="https://img.shields.io/badge/LinkedIn-0B1221?style=for-the-badge&logo=linkedin&logoColor=38BDF8" alt="LinkedIn" />
  </a>
  <a href="https://github.com/sandesh-chhetri/it-support-homelab">
    <img src="https://img.shields.io/badge/IT_Homelab-0B1221?style=for-the-badge&logo=github&logoColor=22C55E" alt="IT Homelab" />
  </a>
  <a href="https://writegy.onrender.com">
    <img src="https://img.shields.io/badge/Live_App:_Writegy-0B1221?style=for-the-badge&logo=render&logoColor=38BDF8" alt="Writegy Live" />
  </a>
  <img src="https://img.shields.io/badge/Darwin%2C_NT-Australia-0B1221?style=for-the-badge&logo=googlemaps&logoColor=94A3B8" alt="Location" />
</div>

---

### About Me

I'm **Sandesh Chhetri**, an IT graduate and Master of ICT candidate based in **Darwin, NT**.

I started out building full-stack web apps, mobile apps, and backend APIs in Java, Python, and React. Now I'm focusing on **L1/L2 IT Support, Systems Administration, Networking, and Cloud Infrastructure**, combining troubleshooting and automation with hands-on Windows, Active Directory, and Azure labs.

```powershell
PS C:\Users\sandesh> Get-EngineerProfile

Education      : Master of ICT (Expected Feb 2028) | Bachelor of IT (Completed 2025)
Certification  : ITIL 4 Foundation (Active)
Current_Study  : Microsoft Azure Administrator (AZ-104) & Cisco Networking (CCNA)
Target_Path    : L1/L2 IT Support -> Systems Administration -> Cloud Engineering
Strengths      : Incident Triage, TCP/IP Diagnostics, Hybrid Identity, Automation & Full-Stack Dev
```

---

### Homelab & Infrastructure Roadmap Architecture

I'm building my **[IT Support & Systems Administration Homelab](https://github.com/sandesh-chhetri/it-support-homelab)** step by step to practise service desk workflows alongside hands-on Windows, networking, identity, and cloud labs:

```mermaid
flowchart LR
    subgraph ITSM["Phase 1: Service Desk (Completed - Simulated)"]
        JSM["Jira Service Management<br/>(ITSD-1 to ITSD-5)"]
        ESC["Triage, SLA & L2<br/>Escalation Workflows"]
        JSM --> ESC
    end

    subgraph NET["Phase 2: Windows & Networking"]
        WIN["Windows 10/11<br/>Event Viewer & Services"]
        TCP["TCP/IP, DHCP, DNS<br/>ipconfig / nslookup / tracert"]
        WIN --> TCP
    end

    subgraph IAM["Phase 3: Hybrid Identity"]
        AD["Windows Server<br/>AD DS & Group Policy"]
        ENTRA["Microsoft Entra ID<br/>M365 & Intune"]
        AD <--> ENTRA
    end

    subgraph CLOUD["Phase 4: Automation & Cloud"]
        PS["PowerShell<br/>Provisioning & Diagnostics"]
        AZ["Microsoft Azure<br/>VMs, VNets & RBAC"]
        PS --> AZ
    end

    ITSM --> NET --> IAM --> CLOUD

    style ITSM fill:#0B1221,stroke:#22C55E,color:#E2E8F0
    style NET fill:#0B1221,stroke:#38BDF8,color:#E2E8F0
    style IAM fill:#0B1221,stroke:#0EA5E9,color:#E2E8F0
    style CLOUD fill:#0B1221,stroke:#38BDF8,color:#E2E8F0
```

---

### Featured Projects & Case Studies

#### 1. [IT Support & Systems Administration Homelab](https://github.com/sandesh-chhetri/it-support-homelab) `Active`
Structured IT support portfolio covering Jira Service Management ticketing, Windows/networking troubleshooting, Active Directory, PowerShell, and Azure fundamentals.
<details>
<summary><b>View architecture, tickets & scope</b></summary>

- **Phase 1 (Jira ITSM - Simulated Scenarios):** Built an Enterprise IT Service Desk (`ITSD`) project with 5 end-to-end tickets covering M365 account lockouts, APIPA/DHCP Wi-Fi drops, Outlook cached-credential disconnects, multi-user VPN L2 escalation, and manager-approved new starter RBAC access.
- **Documentation Standard:** Every ticket separates internal technical notes from customer replies, includes screenshots as evidence, and clearly separates simulated ticketing from hands-on lab work.
- **Tools:** Jira Service Management, Windows 10/11, PowerShell, Windows Server (AD DS), Microsoft Entra ID, Git/GitHub.

</details>

#### 2. [Writegy](https://writegy.onrender.com) - Full-Stack AI Writing & Infinite-Canvas Note App
Live web app combining an AI grammar assistant with an infinite drawing/note canvas (with Apple Pencil support), JWT authentication, and cloud storage.
<details>
<summary><b>View technical stack & deployment</b></summary>

- **Backend:** Java 21, Spring Boot 3.4, REST APIs, JWT authentication.
- **Frontend:** React 18, Vite, Tailwind CSS, `tldraw` canvas engine.
- **Data & Cloud:** Supabase (PostgreSQL, Auth, Storage) deployed live on Render.
- **Infra/Cloud takeaway:** Hands-on experience managing environment variables, authentication flows, database schemas, CORS/networking issues, and live cloud deployments.

</details>

#### 3. Job-Hunter-AU - Automated Job Scraper & Alert Pipeline
Python automation workflow running on scheduled GitHub Actions to scrape local Darwin casual, part-time, and IT job boards and push filtered matches straight to Telegram.
<details>
<summary><b>View automation workflow</b></summary>

- **Problem Solved:** Replaced manual daily checking across multiple job boards with automated scraping, deduplication, keyword filtering, and instant push notifications.
- **Stack:** Python, GitHub Actions (cron CI/CD workflows), Telegram Bot API.

</details>

#### 4. Additional Projects
- **SpeakUp (Capstone Mobile App):** Cross-platform public-speaking practice app built with **React Native (Expo)** and **Firebase Authentication / AsyncStorage**.
- **BookExchangeCentral:** University team web app for student textbook exchanges built with **PHP, JavaScript, and MySQL**.

---

### Technical Toolkit

| Domain | Tools & Technologies |
| :--- | :--- |
| **ITSM & Support** | Jira Service Management, ITIL 4 Practices, Incident Triage, L2 Escalation, Service Requests, Documentation |
| **Systems & Identity** | Windows 10/11, Windows Server (AD DS), Group Policy (GPO), Microsoft Entra ID, Microsoft 365, Intune, Linux (WSL / VM) |
| **Networking** | TCP/IP, IPv4, DNS, DHCP, Default Gateways, VPN Concepts, `ipconfig`, `ping`, `nslookup`, `tracert`, Cisco Packet Tracer |
| **Cloud & Automation** | Microsoft Azure (VMs, VNets, IAM), PowerShell, GitHub Actions, Python Scripting, Git & GitHub |
| **Software & Databases** | Java 21, Spring Boot, Python, JavaScript, React, React Native, PHP, PostgreSQL, MySQL, Supabase, Firebase |

---

### Activity & Telemetry

<div align="center">
  <img width="100%" src="https://github-profile-summary-cards.vercel.app/api/cards/profile-details?username=sandesh-chhetri&theme=tokyonight&bg_color=0B1221&title_color=38BDF8&icon_color=22C55E&chart_color=38BDF8&border_color=1E3A5F" alt="Profile Activity Chart" />
</div>

<div align="center">
  <img height="165" src="https://github-stats-extended.vercel.app/api?username=sandesh-chhetri&show_icons=true&theme=tokyonight&bg_color=0B1221&title_color=38BDF8&icon_color=22C55E&border_color=1E3A5F" alt="GitHub Stats" />
  <img height="165" src="https://github-stats-extended.vercel.app/api/top-langs/?username=sandesh-chhetri&layout=compact&theme=tokyonight&bg_color=0B1221&title_color=38BDF8&border_color=1E3A5F" alt="Top Languages" />
</div>

---

<div align="center">
  <sub>Open to L1/L2 IT Support, Service Desk, and Junior Systems Administration opportunities in Darwin, NT (and remote across Australia).</sub>
</div>
