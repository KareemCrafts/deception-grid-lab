# Lessons Learned

## What Worked Well

**Honey account naming convention matters.** Accounts named `Domain_Admin_Old`, `Backup_Admin`, and `svc_sql_prod` immediately attracted attack tools during simulation. Attackers (and their tools) prioritize accounts that suggest elevated privileges. A honey account named `test_user` would be ignored — naming is part of the deception design.

**Canary tokens provide out-of-band alerting.** When the attacker accessed honey files, canary tokens triggered email alerts with the attacker's IP, user-agent, and timestamp — intelligence that Wazuh alone couldn't provide since it only sees the Windows Server side. The combination of both gave full visibility.

**Layered deception eliminates blind spots.** T-Pot caught external probes, canary tokens caught file access, and AD honey accounts caught lateral movement. An attacker can't move through the network without hitting at least one deception layer.

**Wazuh's MITRE ATT&CK auto-mapping is powerful.** Without writing a single custom rule, Wazuh automatically categorized the password spray as T1078/T1110 and the NTLM authentication as T1550.002. Custom rules enhance this but the baseline detection is already strong.

## What I Would Improve at Enterprise Scale

**Integrate T-Pot into Wazuh.** Currently T-Pot and Wazuh are separate dashboards. In production, T-Pot logs should flow into Wazuh via Filebeat so the SOC team has a single pane of glass for all deception alerts.

**Automate honey account password rotation.** Static passwords on honey accounts are a risk — if an attacker discovers the deception, they can fingerprint and avoid those accounts. Monthly rotation with automated scripts would maintain operational security.

**Deploy endpoint-level deception on workstations.** All honey files were on the server. Real attackers often start on a compromised workstation and look for credentials there first. Placing canary tokens in browser password stores, `.ssh` directories, and config files on workstation images would catch attackers earlier in the kill chain.

**Add honey GPOs.** Group Policy Objects with embedded fake credentials are a high-value deception target. Attackers running `Get-GPPPassword` or similar tools would trigger immediate alerts.

**Implement active response.** Currently, deception alerts require manual triage. In production, a Wazuh active response script could automatically isolate the source IP or disable the compromised account when a honey account alert fires — reducing dwell time from hours to seconds.

**Scale with commercial platforms.** For environments with thousands of endpoints, manual honey account management doesn't scale. Platforms like SentinelOne Singularity Hologram or Zscaler Deception automate decoy deployment, rotation, and management across the entire network.
