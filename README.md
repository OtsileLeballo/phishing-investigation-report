
# Phishing Email Investigation Report

# Overview
This repository contains a completed phishing investigation report based on a simulated Wells Fargo typosquatting attack.

# Skills Demonstrated
- Email header analysis (SPF, DKIM, DMARC)
- URL reputation checking via VirusTotal
- MITRE ATT&CK mapping (T1566 - Phishing)
- IOC extraction and documentation
- Security report writing

# Report File
- [Full Investigation Report (PDF)](WellsFargo_Phishing_Report.pdf)

- [Raw Email Source Code](email_source.eml)

# Tools Used
- MXToolbox Email Header Analyzer
- VirusTotal
- WHOIS lookup
- MITRE ATT&CK Framework

# Key Findings
| Finding | Verdict |
|---------|---------|
| Sender domain `wellsfarg0-secure.com` | ❌ Typosquatting |
| SPF/DKIM/DMARC | ❌ All failed |
| Malicious URL | ❌ 15/90 vendors flagged |
| Urgency language | ❌ Phishing tactic |

# Related IOCs (Indicators of Compromise)
- `alerts@wellsfarg0-secure.com`
- `wellsfarg0-secure.com`
- `https://wellsfarg0-secure.com/verify/account`

# MITRE ATT&CK Techniques
- T1566 - Phishing
- T1566.002 - Spearphishing Link


~This report was created for educational and portfolio purposes.~
