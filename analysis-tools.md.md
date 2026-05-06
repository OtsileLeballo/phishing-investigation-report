# Analysis Methodology

## Steps Taken
1. Extracted email headers from raw .eml file
2. Pasted headers into MXToolbox analyzer
3. Interpreted SPF/DKIM/DMARC failures
4. Submitted malicious URL to VirusTotal
5. Mapped findings to MITRE ATT&CK
6. Documented IOCs for blocklisting

## Commands Used
```bash
# WHOIS lookup of suspicious domain
whois wellsfarg0-secure.com

# DNS check for SPF record
dig wellsfargo.com TXT