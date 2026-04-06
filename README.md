# Enterprise Deception Grid — Active Defense Lab

> A multi-layered deception infrastructure simulating enterprise-grade active defense, featuring honeypots, canary tokens, Active Directory honey accounts, and centralized SIEM detection with Wazuh — all mapped to MITRE ATT&CK.

## Project Overview

This project demonstrates how organizations deploy **deception technology** to detect attackers who bypass traditional security controls. Unlike signature-based detection that relies on known patterns, deception creates fake assets that should never be touched by legitimate users — making any interaction a confirmed indicator of compromise with near-zero false positives.

The lab implements three enterprise deception layers monitored by a centralized SIEM, simulating a realistic attack scenario from initial reconnaissance through credential compromise and data exfiltration.

## Architecture

```
┌─────────────────────────────────────────────────────────────────┐
│                        INTERNET                                  │
│                    (Real Attackers)                               │
└──────────────────────────┬──────────────────────────────────────┘
                           │
                           ▼
┌──────────────────────────────────────────────────────────────────┐
│                   T-POT HONEYPOT SERVER                          │
│              (Ubuntu - External Deception)                        │
│                                                                  │
│   ┌──────────┐ ┌──────────┐ ┌──────────┐ ┌──────────┐          │
│   │Honeytrap │ │ Cowrie   │ │ Dionaea  │ │ ConPot   │          │
│   │  11,000+ │ │  8,000+  │ │   95+    │ │   87+    │          │
│   │  attacks │ │  attacks │ │  attacks │ │  attacks │          │
│   └──────────┘ └──────────┘ └──────────┘ └──────────┘          │
│                                                                  │
│   Layer 1: External Perimeter Deception                          │
│   19,000+ real attack attempts captured                          │
└──────────────────────────────────────────────────────────────────┘

┌──────────────────────────────────────────────────────────────────┐
│                    INTERNAL NETWORK                               │
│                  192.168.254.0/24                                 │
│                                                                  │
│  ┌────────────────────────────────────────────────────────┐      │
│  │     WINDOWS SERVER 2019 — DOMAIN CONTROLLER            │      │
│  │     WIN-J9RNKECAEDA (192.168.254.142)                  │      │
│  │     Domain: kareem.local                                │      │
│  │                                                        │      │
│  │  Layer 2: Endpoint Deception                           │      │
│  │  ┌─────────────────────────────────────────┐           │      │
│  │  │ Honey Files (Canary Token-Embedded)     │           │      │
│  │  │  • aws_credentials.txt (AWS Keys Token) │           │      │
│  │  │  • IT_Passwords_2025.docx (Word Token)  │           │      │
│  │  │  • HR_Salary_Report_Q4.pdf (PDF Token)  │           │      │
│  │  │  • Internal_Portal.txt (Web Bug Token)  │           │      │
│  │  │  • system_backup_tool.exe (EXE Token)   │           │      │
│  │  │  Shared via: \\server\IT_Department     │           │      │
│  │  └─────────────────────────────────────────┘           │      │
│  │                                                        │      │
│  │  Layer 3: Active Directory Deception                   │      │
│  │  ┌─────────────────────────────────────────┐           │      │
│  │  │ Honey Accounts:                         │           │      │
│  │  │  • Domain_Admin_Old (HTTP SPN)          │           │      │
│  │  │  • Backup_Admin (MSSQL SPN)             │           │      │
│  │  │  • svc_sql_prod (MSSQL SPN)             │           │      │
│  │  │  • sarah.jones, j.smith, lily.smith     │           │      │
│  │  │                                         │           │      │
│  │  │ Honey SPNs (Kerberoasting Bait):        │           │      │
│  │  │  • MSSQLSvc/sql-server:1433             │           │      │
│  │  │  • HTTP/webportal.kareem.local          │           │      │
│  │  │  • MSSQLSvc/backup-db:1433              │           │      │
│  │  └─────────────────────────────────────────┘           │      │
│  └────────────────────────────────────────────────────────┘      │
│                                                                  │
│  ┌──────────────────────┐    ┌──────────────────────┐           │
│  │   WAZUH SIEM         │    │   KALI LINUX         │           │
│  │   (Ubuntu)           │◄───│   (Attack Simulation)│           │
│  │                      │    │                      │           │
│  │  Central Detection   │    │  Tools Used:         │           │
│  │  • Custom Rules      │    │  • nmap              │           │
│  │  • MITRE ATT&CK Map │    │  • crackmapexec      │           │
│  │  • Event Correlation │    │  • kerbrute          │           │
│  │  • Alert Dashboard   │    │  • impacket          │           │
│  │                      │    │  • smbclient         │           │
│  └──────────────────────┘    └──────────────────────┘           │
│                                                                  │
│  ┌──────────────────────┐                                       │
│  │  CANARYTOKENS.ORG    │                                       │
│  │  (External Alerting) │                                       │
│  │  • Email alerts on   │                                       │
│  │    file access       │                                       │
│  │  • IP geolocation    │                                       │
│  │  • User-agent capture│                                       │
│  └──────────────────────┘                                       │
└──────────────────────────────────────────────────────────────────┘
```

## Attack Simulation & Detection Results

### Phase 1 — Network Reconnaissance
| Step | Tool | Technique | MITRE ATT&CK | Wazuh Detection |
|------|------|-----------|--------------|-----------------|
| Network Scan | nmap | Port scanning (88, 135, 139, 445) | T1046 | Network scan alerts |
| Domain Enumeration | crackmapexec | SMB banner grab — discovered `kareem.local` | T1018 | SMB connection logs |

### Phase 2 — Username Harvesting
| Step | Tool | Technique | MITRE ATT&CK | Wazuh Detection |
|------|------|-----------|--------------|-----------------|
| Kerberos User Enum | kerbrute | Pre-auth enumeration — found 5 valid accounts | T1087.002 | Event ID 4768 |

**Discovered accounts:** `j.smith`, `sarah.jones`, `backup_admin`, `domain_admin_old`, `svc_sql_prod`

### Phase 3 — Credential Attack
| Step | Tool | Technique | MITRE ATT&CK | Wazuh Detection |
|------|------|-----------|--------------|-----------------|
| Password Spray | crackmapexec | 45 login attempts across 5 accounts | T1110.003 | Event ID 4625 (x43 failures) |
| Credential Compromise | crackmapexec | Cracked `domain_admin_old` and `sarah.jones` | T1078.002 | Event ID 4624 + Rule 92657 |

### Phase 4 — Lateral Movement & Data Exfiltration
| Step | Tool | Technique | MITRE ATT&CK | Wazuh Detection |
|------|------|-----------|--------------|-----------------|
| Share Enumeration | smbclient | Discovered `IT_Department` share | T1135 | Event ID 5140 |
| File Exfiltration | smbclient | Downloaded 5 honey files | T1039 | Event ID 5145 |
| Canary Token Trigger | curl | Web bug token triggered from Kali | T1071.001 | Canary alert (email + IP) |
| EXE Token Trigger | execution | Custom EXE canary triggered via DNS | T1071.004 | Canary alert (DNS callback) |

### Phase 5 — Kerberoasting
| Step | Tool | Technique | MITRE ATT&CK | Wazuh Detection |
|------|------|-----------|--------------|-----------------|
| SPN Enumeration | impacket-GetUserSPNs | Discovered 7 SPNs on 3 honey accounts | T1558.003 | Event ID 4769 |
| Hash Extraction | impacket-GetUserSPNs | Extracted krb5tgs hashes for offline cracking | T1558.003 | Encryption type 0x17 (RC4) |

## Custom Wazuh Detection Rules

Custom rules written to specifically detect interactions with deception assets. Located in `wazuh-rules/honey_account_rules.xml`.

| Rule ID | Level | Description | Trigger |
|---------|-------|-------------|---------|
| 100100 | 12 | Any auth attempt against honey account | Login to deception account |
| 100101 | 13 | Failed logon to honey account | Brute force / spray |
| 100102 | 15 | Successful logon to honey account | Credential compromise |
| 100110 | 14 | Kerberos ticket request for honey SPN | Kerberoasting |
| 100111 | 12 | Kerberos TGT for honey account | AD enumeration |
| 100120 | 12 | Access to honey file share | Share browsing |
| 100121 | 13 | Honey file accessed | File exfiltration |
| 100130 | 14 | Password spray pattern (5+ in 2 min) | Spray detection |
| 100140 | 11 | Directory service access to honey object | BloodHound / LDAP enum |

## MITRE ATT&CK Coverage

Techniques detected by the deception grid:

| Tactic | Technique | ID | Deception Layer |
|--------|-----------|-----|-----------------|
| Reconnaissance | Network Scanning | T1046 | T-Pot |
| Initial Access | Valid Accounts: Domain | T1078.002 | AD Honey Accounts |
| Credential Access | Password Spraying | T1110.003 | AD Honey Accounts |
| Credential Access | Kerberoasting | T1558.003 | Honey SPNs |
| Discovery | Account Discovery: Domain | T1087.002 | AD Honey Accounts |
| Discovery | Network Share Discovery | T1135 | Honey File Share |
| Lateral Movement | SMB/Windows Admin Shares | T1021.002 | Honey File Share |
| Collection | Data from Network Shared Drive | T1039 | Honey Files |
| Defense Evasion | Use Alternate Authentication Material | T1550.002 | AD Honey Accounts |

## Tools & Technologies

| Category | Tool | Purpose |
|----------|------|---------|
| Honeypot Platform | T-Pot (Honeytrap, Cowrie, Dionaea, ConPot) | External attack capture |
| SIEM | Wazuh 4.7.5 | Centralized detection and alerting |
| Canary Tokens | canarytokens.org | File-level deception with email alerting |
| Domain Controller | Windows Server 2019 | Active Directory honey accounts and SPNs |
| Attack Simulation | Kali Linux (nmap, crackmapexec, kerbrute, impacket) | Red team validation |

## Repository Structure

```
deception-grid-lab/
├── README.md
├── wazuh-rules/
│   └── honey_account_rules.xml        # Custom detection rules
├── phase1-tpot/
│   ├── setup-guide.md
│   └── screenshots/                    # T-Pot dashboards, attack maps
├── phase2-endpoint-deception/
│   ├── canary-tokens-setup.md
│   └── alert-examples/                 # Canary token trigger evidence
├── phase3-ad-deception/
│   ├── ad-honey-accounts.md
│   ├── spn-setup.md
│   └── kerberoasting-detection.md
├── phase4-siem/
│   ├── wazuh-setup.md
│   └── detection-screenshots/          # Wazuh alert evidence
├── phase5-threat-intel/
│   └── threat-intelligence-report.pdf  # CISO-ready report
└── lessons-learned.md
```

## Lessons Learned

**What worked well:**
- Honey accounts with enticing names (Domain_Admin_Old, svc_sql_prod) attracted attack tools immediately during simulation
- Canary tokens provided external alerting with attacker IP, user-agent, and geolocation — data not available from Wazuh alone
- Layered deception (network + endpoint + AD) ensured multiple detection opportunities regardless of attack path
- MITRE ATT&CK mapping in Wazuh automatically correlated attack techniques without manual rule tuning

**What I would improve at enterprise scale:**
- Automate honey account rotation — static deception assets become known to persistent attackers
- Integrate T-Pot logs into Wazuh for a single-pane-of-glass view across all deception layers
- Deploy honey tokens on workstations, not just servers — lateral movement often starts from compromised endpoints
- Add honey GPOs with embedded credentials to detect Group Policy enumeration
- Implement automated incident response (SOAR integration) when deception alerts fire — block attacker IP, isolate compromised host, notify SOC
- Use commercial deception platforms (SentinelOne Singularity Hologram, Zscaler Deception) for broader coverage and automated decoy deployment

## Author

**Kareem Tamer Yousef**
- GitHub: [KareemCrafts](https://github.com/KareemCrafts)
- LinkedIn: [kareem-alshaer-b540a8297](https://linkedin.com/in/kareem-alshaer-b540a8297)
- Certifications: BTL1, Fortinet NSE 1-3
