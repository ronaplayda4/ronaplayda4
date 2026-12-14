# Rona Playda

**SOC Analyst · CompTIA Security+ · Cybersecurity B.S.**

[Portfolio](https://ronaplayda4.github.io/) · [Threat hunts](https://github.com/ronaplayda4/MYDFIR-Forge-Threat-Hunt-Portfolio)

I investigate suspicious activity across Windows, Linux, cloud identities and network traffic. In each case, I build a timeline, check the alert against a second source and explain what the evidence supports.
## 🤝 Let's Connect

I'm open to opportunities in SOC Analysis, Security Operations,
Threat Hunting, and Incident Response.

📍 Manchester, NH | Open to Remote Opportunities

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/rona-playda-705b5927b/)
[![Email](https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white)](rona.playda2026@outlook.com)
[![Portfolio](https://img.shields.io/badge/Portfolio-008080?style=for-the-badge&logo=github&logoColor=white)](https://ronaplayda4.github.io/)
## Featured investigation · NemesIIS

### What ran before the web shell appeared?

In a MYDFIR lab, I used **Splunk** to trace an IIS compromise from a web server to a domain controller. I compared the first process launches with the web shell file creation time and found that the attacker could already run commands.

> **The finding that changed my assessment**  
> A Windows service reported a startup failure. Just **38 milliseconds earlier**, Sysmon had recorded its executable running as SYSTEM on the domain controller. That timestamp changed how I assessed the impact.

[**Read the investigation and see the Splunk searches →**](https://github.com/ronaplayda4/NemesIIS-IIS-Exploitation-and-Lateral-Movement) · [PDF report](https://github.com/ronaplayda4/NemesIIS-IIS-Exploitation-and-Lateral-Movement/blob/main/NemesIIS_Incident_Investigation_Splunk_Rona_Playda.pdf)

## Selected casework

| Investigation | How I reached my assessment |
| --- | --- |
| [Linux backdoor](https://github.com/ronaplayda4/SOC-Linux-Backdoor-Investigation) | I traced suspicious SSH access to malicious process execution and reviewed outbound connections in Defender XDR. **High-severity true positive.** |
| [Windows registry alert](https://github.com/ronaplayda4/microsoft-defender-xdr-run-registry-investigation.) | I checked the process tree, digital signatures and recurring `RunOnce` changes. The evidence pointed to a Microsoft Edge update and cleanup. **Benign.** |
| [Microsoft 365 identity compromise](https://github.com/ronaplayda4/cloud-identity-compromise-investigation) | I used KQL in Sentinel and Defender XDR to investigate a successful sign-in after several unsuccessful attempts and assess the surrounding account activity. |
| [DarkGate and Sliver network traffic](https://github.com/ronaplayda4/zeek-suricata-malware-traffic-analysis) | I worked through two separate packet captures, tracing DarkGate delivery with Zeek and Suricata and examining Sliver command-and-control alerts in Suricata. |

## More hands-on work

[Network discovery with Wireshark](https://github.com/ronaplayda4/mitre-attack-network-service-discovery-wireshark) · [YARA rule tuning with REMnux](https://github.com/ronaplayda4/remnux-yara-rule-development-and-tuning) · [GNS3 and VMware lab](https://github.com/ronaplayda4/gns3-vmware-network-infrastructure-lab)

I’m completing my bachelor’s degree in cybersecurity and practicing incident response through MYDFIR Forge. The investigations above use training environments and controlled captures.
