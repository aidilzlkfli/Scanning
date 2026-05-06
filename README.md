Here's the normal Markdown format without columns, just like your Lian_Yu code:

markdown
# Vulnerability Analysis - LAB W7

## Description

| | |
|---|---|
| **Course Code** | IKB21004 & IKB21403 |
| **Task** | File Analysis - Scanning Result |
| **Difficulty** | Intermediate |
| **Category** | Vulnerability Assessment, Network Analysis |
| **Techniques Used** | Packet Analysis, OS Fingerprinting, Vulnerability Interpretation, Nessus Analysis |
| **Tools Used** | Wireshark, Nmap, Nessus |

### Overview

This lab focuses on analyzing network scan results, interpreting Nmap outputs to identify vulnerable services, performing OS fingerprinting using TTL values, and analyzing Nessus scan findings including the critical Ghostcat vulnerability.



## Question 1: Analyse packet1.pcap and find the flag.

**Instructions:** Open packet1.pcap in Wireshark and analyze the captured packets to locate the flag.

**Steps:**
1. Open packet1.pcap in Wireshark
2. Follow TCP streams or inspect packet details
3. Look for hidden strings or flag patterns


<img width="595" height="141" alt="image" src="https://github.com/user-attachments/assets/21953219-166b-4845-93b7-9f9f6175ef96" />

<img width="467" height="71" alt="image" src="https://github.com/user-attachments/assets/8ad5d4ef-606e-4846-90a5-fa996a80197a" />

---

## Question 2: Analyse packet2.pcap and find the flag.

**Instructions:** Open packet2.pcap in Wireshark and analyze the captured packets to locate the flag.

**Steps:**
1. Open packet2.pcap in Wireshark
2. Follow TCP streams or inspect packet details
3. Look for hidden strings or flag patterns

<img width="595" height="109" alt="image" src="https://github.com/user-attachments/assets/8fb58c31-4466-45fd-aacb-cef19b17b189" />


<img width="595" height="128" alt="image" src="https://github.com/user-attachments/assets/89b52274-20e8-410e-9f73-6538a777556a" />

<img width="929" height="200" alt="image" src="https://github.com/user-attachments/assets/5156db53-4def-4c37-8d9e-e31f0ba855cc" />

<img width="595" height="233" alt="image" src="https://github.com/user-attachments/assets/215127f4-4d4f-4aae-b0ef-ecaad8e22593" />

<img width="595" height="285" alt="image" src="https://github.com/user-attachments/assets/5633f252-cc35-41c6-8218-747f6fae4ef9" />

the Flag is SUCTF2023{EXMACHINAAVA}
---

## Question 3: Interpret an Nmap Output

### Nmap Scan Results

```
PORT     STATE SERVICE       VERSION
21/tcp   open  ftp           vsftpd 2.3.4
22/tcp   open  ssh           OpenSSH 5.3p1
80/tcp   open  http          Apache 2.2.8
139/tcp  open  netbios-ssn
445/tcp  open  microsoft-ds  Windows 7 Professional 7601 Service Pack 1
```

### 1. What can an attacker do with each port?

| Port | Service | Version | Attack Vector |
|------|---------|---------|----------------|
| 21/tcp | FTP | vsftpd 2.3.4 | **Backdoor Command Execution:** Sending a username with `:)` grants shell access |
| 22/tcp | SSH | OpenSSH 5.3p1 | **Brute Force:** User enumeration and credential brute-forcing |
| 80/tcp | HTTP | Apache 2.2.8 | **Web Exploitation:** Path traversal, directory listing, CGI exploits |
| 139/445 | SMB | Windows 7 SP1 | **Remote Code Execution:** EternalBlue (MS17-010) and SMB relay attacks |

### 2. What vulnerabilities are likely present based on the version?

- vsftpd 2.3.4: Backdoor command execution vulnerability
- Windows 7 SP1: MS17-010 (EternalBlue) vulnerability
- Apache 2.2.8: HTTP request smuggling and DoS (CVE-2007-6750)

### 3. Which one is the highest risk and why?

Port 21 (FTP) is the most dangerous. The backdoor is simple to exploit, requires no credentials, and provides instant shell access.

### 4. What attack path can be built from this?

- **Step 1:** Exploit vsftpd backdoor on Port 21 for initial shell access
- **Step 2:** Escalate privileges to SYSTEM using ms16-032
- **Step 3:** Dump credentials or attack SMB port (MS17-010) for persistence

### 5. What should be the remediation?

- Remove/block FTP if not needed. Patch vsftpd immediately
- Update or retire Windows 7 (EOL). Update Apache
- Apply SMB patches (KB4012212) or disable SMBv1

![Screenshot - Nmap Analysis](screenshot-nmap-analysis.png)

---

## Question 4: Identify the OS (OS Fingerprinting) - TTL

### Sample 1

<img width="507" height="178" alt="image" src="https://github.com/user-attachments/assets/86b02d3b-5ef4-47a9-aa0c-41258b8c5f60" />


**Answer: Linux OS**

### Sample 2

<img width="283" height="193" alt="image" src="https://github.com/user-attachments/assets/7f51a969-4607-48fd-ae82-35601909556b" />


**Answer: Windows 7**

### Sample 3

<img width="518" height="119" alt="image" src="https://github.com/user-attachments/assets/bc59259f-3187-4bb1-808d-a163c9065597" />


**Answer: Windows 10/11**

### TTL Reference Guide

| TTL Value | Typical OS |
|-----------|------------|
| 64 | Linux / Unix |
| 128 | Windows 7 / 8 / 10 / 11 |
| 255 | Cisco / Solaris |

![Screenshot - OS Fingerprinting](screenshot-osfingerprint.png)

---

## Question 5: Analyse the Nessus file

### Ghostcat Vulnerability Analysis

Upload `Network_Scan.nessus` to Nessus and analyze the findings. Focus on critical or high findings identified in the analysis named **"Ghostcat"**.

### Findings

**1. What is the affected Port number?**

Port 6667/tcp/icp

**2. What is the affected protocol?**

AJP (Apache JServ Protocol) / TCP

**3. What is the CVSS Score of vulnerability found?**

10.0 (Critical) - CVSS v3.0 Base score

**4. Can you find any exploit related to this vulnerability?**

Yes - Public exploits available on:
- Exploit-DB (EDB-49039)
- GitHub

**5. Find CVE for this vulnerability.**

CVE-2020-1938 (also related: CVE-2020-1745)

### Ghostcat Vulnerability Overview

| Attribute | Value |
|-----------|-------|
| Vulnerability Name | Ghostcat |
| Affected Component | Apache Tomcat AJP Protocol |
| CVSS Score | 10.0 (Critical) |
| CVE ID | CVE-2020-1938 |
| Impact | File reading, Remote Code Execution |

<img width="595" height="246" alt="image" src="https://github.com/user-attachments/assets/d8383e9f-58d1-4cd3-ae2e-1bc5b363b2f2" />


---

## Summary

| Question | Task | Key Findings |
|----------|------|--------------|
| Q1 | packet1.pcap Analysis | Flag found |
| Q2 | packet2.pcap Analysis | Flag found |
| Q3 | Nmap Interpretation | vsftpd backdoor, EternalBlue vulnerability |
| Q4 | OS Fingerprinting | Linux (TTL=64), Windows (TTL=128) |
| Q5 | Nessus Analysis | Ghostcat (CVE-2020-1938), CVSS 10.0 |

---

## Remediation Summary

| Vulnerability | Affected Service | CVSS | Remediation |
|---------------|-----------------|------|-------------|
| vsftpd Backdoor | FTP 21/tcp | Critical | Update vsftpd or remove service |
| EternalBlue (MS17-010) | SMB 139/445 | Critical | Apply KB4012212, disable SMBv1 |
| HTTP Request Smuggling | HTTP 80/tcp | Medium | Update Apache to latest version |
| Ghostcat | AJP 6667/tcp | Critical (10.0) | Update Tomcat, disable AJP if unused |

---

## Tools Used

- `Wireshark` - Packet analysis
- `Nmap` - Network scanning and OS fingerprinting
- `Nessus` - Vulnerability scanning
- `TTL Analysis` - OS identification
```
