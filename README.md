<p align="center">
  <img src="./banner.svg" width="100%" alt="Pixel art banner: a knight guards a moonlit castle wall, deflects a dragon's fire, and slays it" />
</p>

<p align="center">
  <a href="https://sonmez-ozan.github.io"><img src="https://img.shields.io/badge/Portfolio-SOC%20Console-1E90FF?style=for-the-badge&logo=githubpages&logoColor=white" alt="Portfolio" /></a>
  <a href="https://linkedin.com/in/ozansnmez"><img src="https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
</p>

<p align="center"><img src="./divider.svg" width="100%" alt="" /></p>

## 🛡️ About Me

I'm working toward a SOC analyst role by building a security lab at home and attacking it myself.

It runs on Proxmox behind pfSense, with the network split into VLANs. Wazuh is the SIEM and Suricata watches the traffic. When I brute-force SSH from inside the lab, Suricata flags it with a rule I wrote, Wazuh picks up the alert, and active response blocks the attacking IP.

Next I'm taking it into Azure: an Azure VM reporting back to the same Wazuh server over a WireGuard tunnel, with Entra ID sign-in logs and network flow logs coming in as well. After that come identity, a DevSecOps pipeline, and attack simulation with incident response.

Every project has its own repo with the configs, the rules, and the problems I hit along the way.

<p align="center"><img src="./divider.svg" width="100%" alt="" /></p>

## ⚔️ Quest Log: Blue Team Lab

| # | Quest | What it covers | Status |
|:-:|---|---|:-:|
| 1 | [soc-lab-infrastructure](https://github.com/sonmez-ozan/soc-lab-infrastructure) | pfSense, VLAN segmentation, firewall policy, core VMs | Cleared |
| 2 | [soc-lab-wazuh](https://github.com/sonmez-ozan/soc-lab-wazuh) | Wazuh SIEM, custom file integrity monitoring, MITRE-mapped brute-force detection, automated active response | Cleared |
| 3 | [soc-lab-suricata](https://github.com/sonmez-ozan/soc-lab-suricata) | Suricata NIDS, custom SSH brute-force rule (T1110), alerts forwarded to Wazuh | Cleared |
| 4 | Azure Hybrid SOC | Azure VM monitored by the home Wazuh server over WireGuard, Defender for Cloud, flow logs, Entra ID sign-in logs | Next |
| 5 | Identity & Access | Entra ID SSO, MFA, Conditional Access, RBAC, sign-in alerting | Planned |
| 6 | DevSecOps Pipeline | GitHub Actions with SAST, dependency, container, and IaC scanning | Planned |
| 7 | Vulnerability Management | Greenbone / OpenVAS scanning and remediation tracking | Planned |
| 8 | Attack Simulation & IR | Atomic Red Team into Wazuh, then a TheHive case and playbook | Planned |

<p align="center"><img src="./divider.svg" width="100%" alt="" /></p>

## 🗡️ Armory

<p>
  <img src="https://img.shields.io/badge/Wazuh-0A2540?style=for-the-badge&logo=wazuh&logoColor=white" alt="Wazuh" />
  <img src="https://img.shields.io/badge/Suricata-0A2540?style=for-the-badge&logoColor=white" alt="Suricata" />
  <img src="https://img.shields.io/badge/pfSense-0A2540?style=for-the-badge&logo=pfsense&logoColor=white" alt="pfSense" />
  <img src="https://img.shields.io/badge/MITRE%20ATT%26CK-0A2540?style=for-the-badge&logoColor=white" alt="MITRE ATT&CK" />
  <img src="https://img.shields.io/badge/Proxmox-1E3A5F?style=for-the-badge&logo=proxmox&logoColor=white" alt="Proxmox" />
  <img src="https://img.shields.io/badge/Docker-1E3A5F?style=for-the-badge&logo=docker&logoColor=white" alt="Docker" />
  <img src="https://img.shields.io/badge/Linux-1E3A5F?style=for-the-badge&logo=linux&logoColor=white" alt="Linux" />
  <img src="https://img.shields.io/badge/Bash-1E3A5F?style=for-the-badge&logo=gnubash&logoColor=white" alt="Bash" />
  <img src="https://img.shields.io/badge/Microsoft%20Azure-0078D4?style=for-the-badge&logoColor=white" alt="Microsoft Azure" />
  <img src="https://img.shields.io/badge/Entra%20ID-0078D4?style=for-the-badge&logoColor=white" alt="Entra ID" />
  <img src="https://img.shields.io/badge/C%23-1E90FF?style=for-the-badge&logoColor=white" alt="C#" />
  <img src="https://img.shields.io/badge/.NET-1E90FF?style=for-the-badge&logo=dotnet&logoColor=white" alt=".NET" />
  <img src="https://img.shields.io/badge/Rust-1E90FF?style=for-the-badge&logo=rust&logoColor=white" alt="Rust" />
  <img src="https://img.shields.io/badge/JavaScript-1E90FF?style=for-the-badge&logo=javascript&logoColor=white" alt="JavaScript" />
</p>

<p align="center"><img src="./divider.svg" width="100%" alt="" /></p>

## 📜 Side Quests

- **[sonmez-ozan.github.io](https://github.com/sonmez-ozan/sonmez-ozan.github.io)**: my portfolio, built to look and work like a SOC analyst console.
- **[jellyfin-homelab](https://github.com/sonmez-ozan/jellyfin-homelab)**: a Jellyfin media server in Proxmox LXC containers that finds subtitles on its own, translates them with a free AI model, and transcribes with Whisper when nothing exists.
- **[examgo-ai](https://github.com/sonmez-ozan/examgo-ai)**: a quiz generator that turns study material into practice questions with a local model through Ollama, fully offline.

<p align="center">
  <img src="./footer.svg" width="100%" alt="Defend. Detect. Document." />
</p>
