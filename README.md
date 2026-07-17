# email-threat-analysis
I built this repo to practice a full email investigation- checking the sender, and the links, and the attachment, the way a SOC Analyst would.

Every email threat has 3 parts to check: **who sent it**, **where the links go**, and **what's in the attachment**. Below is my full process with real screenshots from my own practice.

---

## Whats in This Repo

```
email-threat-analysis/
├── Examples/         # Sample .eml file I practiced on
├── Screenshots/       # All my tool outputs (proof of work)
└── README.md          # Everything is written here
```

---

## 1️) SPF, DKIM & DMARC - Is the Sender Real?

**In simple words:**
- **SPF** - checks if the email came from a server allowed to send for that domain
- **DKIM** - checks if the content was signed by the real domain
- **DMARC** - tells the server what to do if SPF/DKIM fails (block, spam, or allow)

**How I check it:** I open the raw email header and look for `Authentication-Results`. If SPF/DKIM/DMARC show `fail`, that's a big red flag. I also use **MXToolbox** to verify the domain's records directly.

**My real result:** I ran `Microsoft365_Mailbox_Alert2.eml` through MXToolbox. SPF failed, DKIM failed, and no DMARC record was even found - confirming the sender was spoofed.

![MXToolbox Header Analysis](./Screenshots/mxtoolbox-header-analysis.png)

![MXToolbox SPF DKIM DMARC Details](./Screenshots/mxtoolbox-spf-dkim-dmarc-details.png)

---

## 2️) URL Analysis - Is the Link Phishing?

**What I check:**
- Does the shown text match where the link actually goes? (I hover, never click)
- Typosquatting - `paypa1.com`, `0ffice365.com`
- Is the domain very new? (checked via WHOIS)
- Is it already reported on PhishTank?

**My real practice:** I looked up real, verified phishing URLs on PhishTank and found the exact same lookalike-domain pattern I used in my own sample email - confirming these patterns really do show up in the wild.

![PhishTank Homepage](./Screenshots/phishtank-homepage.png)

![PhishTank Verified Phish Example 1](./Screenshots/phishtank-verified-phish-1.png)

![PhishTank Verified Phish Example 2](./Screenshots/phishtank-verified-phish-2.png)

---

## 3️) Attachment Analysis - Is the File Malware?

**Golden rule:** never open an attachment directly. I always hash and sandbox it first.

**My process:** generate the file hash --> check it on VirusTotal --> detonate in a sandbox (Cuckoo / Hybrid Analysis) --> decode with CyberChef if it's base64-encoded.

**My real result:** I tested the same attachment (an EICAR test file - safe, not real malware) across 4 tools and got matching results everywhere.

**VirusTotal - 38/62 vendors flagged it as `EICAR-Test-File`:**

![VirusTotal Detection Results](./Screenshots/virustotal-detection-results.png)

![VirusTotal File Details](./Screenshots/virustotal-file-details.png)

![VirusTotal MITRE Behaviour](./Screenshots/virustotal-mitre-behavior.png)

**Cuckoo Sandbox - 9.7/10 suspicion score:**

![Cuckoo Sandbox Summary](./Screenshots/cuckoo-sandbox-summary.png)

![Cuckoo Sandbox Signatures](./Screenshots/cuckoo-sandbox-signatures.png)

**Hybrid Analysis - cross-check, same verdict:**

![Hybrid Analysis Overview](./Screenshots/hybrid-analysis-overview.png)

**CyberChef - decoding the base64 attachment to see the real content:**

![CyberChef Base64 Decode](./Screenshots/cyberchef-base64-decode.png)

All 4 tools gave the **same SHA256 hash**, confirming I was analysing the same file consistently everywhere.

---

## Tools I Used

| Tool | What It's For |
|---|---|
|  MXToolbox | SPF/DKIM/DMARC record check |
|  PhishTank | Real verified phishing URLs |
|  VirusTotal | Checks files/URLs against 70+ vendors |
|  Cuckoo Sandbox | Safely detonates attachments |
|  Hybrid Analysis | Cross-checks sandbox results |
|  CyberChef | Decodes base64/encoded content |
|  WHOIS | Checks domain age |
|  URLScan.io | Opens links safely in a sandbox |

---

##  About My Sample File

The sample `.eml` in this repo is built for safe practice:
- All URLs are **defanged** (`hxxp://`, `[.]`) so nothing is clickable by accident
- The attachment uses the **EICAR test file** - a harmless, industry-standard file every antivirus flags as "malicious," so I could practice the full workflow without touching real malware

 File: `Examples/Microsoft365_Mailbox_Alert.eml`

---

##  My Verdict

**Confirmed Phishing Email** - failed SPF/DKIM/DMARC, used lookalike domains matching real PhishTank cases, and the attachment was flagged consistently across 4 tools with matching hashes.

---

## ⚠️ Disclaimer

I Built this purely for learning and defensive cybersecurity practice. All samples are simulated or safely defanged - nothing here is meant to spread real malicious content.
