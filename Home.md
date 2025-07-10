# 🕵️ Phishing Email Analysis – Full Walkthrough

---

## 1. Header & Email Path Analysis

The email header was analyzed to trace its journey and identify the originating IP address.

- **Originating IP:** `89.144.44.41`
- **Relay Path:** The email passed through 5 servers, including Microsoft’s infrastructure.
- **Observation:** The initial server was external and unauthenticated.

 <img width="777" height="127" alt="Suspicious IP" src="https://github.com/user-attachments/assets/eb5bcfcd-47c0-451b-97a1-aebfc4617ebb" /> 

Figure 1 – Originating IP (89.144.44.41)`

---

## 2. SPF, DKIM, and DMARC Authentication Results

I examined the email’s authentication mechanisms:

| Mechanism | Result    | Interpretation                                  |
|-----------|-----------|--------------------------------------------------|
| SPF       | None      | No SPF record found – domain not protected      |
| DKIM      | None      | No cryptographic signing – spoofing possible    |
| DMARC     | permerror | Misconfigured or missing – cannot enforce policy|

<img width="792" height="192" alt="SPF,DKIM and DMARC Check" src="https://github.com/user-attachments/assets/ffbca623-e204-4671-80ba-68e594f71853" />  

Figure 2 – SPF Check Result, DKIM Check Result, DMARC Status Output

---

## 3. Sender Identity Verification

The sender's identity was inconsistent:

- **From Address:** `no-reply@access-accsecurity.com`
- **Reply-To Address:** `solutionteamrecognizd03@gmail.com`
- **Claimed Identity:** Microsoft account team
- **Conclusion:** The sender was spoofing a Microsoft identity.

<img width="783" height="80" alt="From address " src="https://github.com/user-attachments/assets/a380d6d6-b6ba-4d75-abf9-bd00ce63c9e8" />

Figure 3 – From Address of sender


<img width="757" height="77" alt="Reply-to address" src="https://github.com/user-attachments/assets/d101b7c0-480c-4086-83e8-c38f20994ac5" />

Figure 4 – Reply-To Address

---

## 4. Exchange Headers – Authentication Behavior

Microsoft-specific headers showed:

- `X-MS-Exchange-Organization-AuthAs: Anonymous`
- `X-MS-Exchange-Organization-AuthSource: MW2NAM04FT048...`

These headers confirmed the email entered Microsoft’s environment **unauthenticated**.

<img width="647" height="75" alt="X-ms header" src="https://github.com/user-attachments/assets/a527d26e-5c5f-4551-aada-d3e45e36d09b" /> 

Figure 5 – AuthAs Header Highlighted  

<img width="716" height="124" alt="X-ms Microsoft" src="https://github.com/user-attachments/assets/aa33258b-db96-4d5a-83a1-802209bd44f4" />

Figure 6 – Organization AuthSource


---


## 5. Delivery Timestamps and Relay Sequence

We examined the `Received` headers to verify timing:

- The email moved rapidly through five mail servers.
- No timestamp inconsistencies, but rapid delivery from an untrusted source is suspicious.

**Indicators of Compromise (IOCs) Extracted:**

- **IP Address:** `89.144.44.41`
- **Malicious Domains:** `access-accsecurity.com`, `atujpdfghher.co.uk`
- **Email Address:** `solutionteamrecognizd03@gmail.com`

**Mapped Tactics:**

- `T1566.001` – Spearphishing via Email  
- `T1585.001` – Spoofed Domain  
- `T1110.003` – Credential Phishing

---

## 7. Conclusion

This was a well-crafted phishing email that:

- Failed all authentication mechanisms
- Used spoofed Microsoft branding and misleading headers
- Contained IOCs aligned with phishing and spoofing behavior

The investigation demonstrated:

- How to extract and interpret key email metadata
- How to confirm spoofing even when messages pass through trusted relays
- How to generate actionable IOCs for defensive teams

---

## Tools Used

- **MXToolbox** – Header and DNS validation  
- **VirusTotal** – IOC verification  
- **Email Header Analyzer** – Structure and path analysis  
- **MITRE ATT&CK Navigator** – Tactic and technique mapping

---

## Next Steps

- Add IOC alerts to SIEM or email filter rules  
- Block identified IPs and domains  
- Educate users to recognize spoofed sender domains  
- Add DMARC monitoring and stricter policies to your own email domains

---
