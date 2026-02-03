# 🛡️ Final Capstone Activity Report (CTF-Style Pentest)

## 📌 Executive Summary

This repository documents the completion of the **Final Capstone Activity** for the Ethical Hacker course. The assessment simulated a penetration test across two networks and required locating four flag codes by exploiting common security weaknesses. 🎯

Key findings across the environment included:
- 💉 SQL Injection leading to credential extraction and remote system access
- 📂 Web server directory listing exposing sensitive files
- 🗂️ Anonymous SMB share access exposing internal files
- 🌐 Cleartext HTTP traffic and directory listing allowing sensitive data discovery through PCAP analysis

All findings include remediation recommendations mapped to the exact weaknesses exploited. ✅

---

## 🎯 Scope

### 🌐 Target Networks
- `10.5.5.0/24`
- `192.168.0.0/24`

### 🖥️ Primary Targets Observed
- `10.5.5.12` (DVWA web application)
- `10.5.5.14` (SMB server)
- `10.5.5.11` (HTTP server discovered via PCAP)
- `192.168.0.10` (SSH target accessed using recovered credentials)

---

## 🧰 Tools Used

- 🦊 Firefox web browser
- 🕵️ Nikto
- 🧭 Nmap
- 📁 smbclient
- 🦈 Wireshark
- 🧾 hashid
- ⚡ hashcat
- 🔑 SSH client

---

## 🧪 Methodology

1. 🔎 Reconnaissance (service discovery, enumeration)
2. 🧩 Vulnerability identification
3. 💥 Exploitation to obtain flags
4. ✅ Validation (confirm access, confirm file content)
5. 🛠️ Remediation recommendations

---

## 💉 Challenge 1: SQL Injection

### 🎯 Objective
Use SQL injection to retrieve user credentials, crack Bob Smith’s password, and use those credentials to access a remote system and retrieve the Challenge 1 flag.

### 🖥️ Target
- DVWA web app: `http://10.5.5.12`
- Security level set to **Low**

### 🧨 Exploitation Summary
- Located DVWA SQL Injection page and confirmed injectable input.
- Determined the query returned **2 columns** (via `ORDER BY` testing).
- Used `UNION SELECT` to extract usernames and password hashes from the `users` table.
- Identified Bob Smith’s account as:
  - Username: `smithy`
  - Hash: `5f4dcc3b5aa765d61d8327deb882cf99`
- Identified hash type as MD5 (32 hex chars; confirmed via `hashid`).
- Cracked the hash using `hashcat` with `rockyou.txt`. 🔓

### ✅ Result
- **Bob Smith password:** `password`

### 🚪 Post-Exploitation (Remote Access)
- SSH login to `192.168.0.10` succeeded using `smithy:password`.
- Flag file located in user home directory:
  - Path: `/home/smithy/my_passwords.txt`
  - Filename: `my_passwords.txt`
  - **Challenge 1 code:** `8748wf8J`

### ⚠️ Impact
- SQL injection allowed extraction of credential material (password hashes).
- Weak hashing and weak password enabled offline cracking.
- Credentials were reusable to access another host via SSH.

### 🛡️ Remediation (Five Methods to Prevent SQL Injection)
1. ✅ Use parameterized queries (prepared statements) for all database access.
2. ✅ Validate and allowlist inputs by type, length, and format (for example numeric-only IDs).
3. ✅ Apply least privilege to the database user account (no broad read access).
4. ✅ Disable verbose SQL errors in production; log server-side only.
5. ✅ Store passwords using strong salted hashing (Argon2, bcrypt, scrypt), not MD5.

---

## 📂 Challenge 2: Web Server Vulnerabilities

### 🎯 Objective
Identify directories exposed via directory listing, locate the challenge file, and extract the Challenge 2 code.

### 🖥️ Target
- Web server: `http://10.5.5.12`

### 🔎 Reconnaissance
- Used Nikto and manual browsing to identify directory listing enabled paths.
- Confirmed directory indexing on:
  - `/dvwa/`
  - `/docs/`
  - `/config/`

### ✅ Discovery and Result
- Located `db_form.html` under:
  - `http://10.5.5.12/config/db_form.html`
- The page revealed the flag directly.
- **Challenge 2 code:** `aWe-4975`

### ⚠️ Impact
- Directory listing exposed internal files and configuration-related resources.
- Attackers can enumerate sensitive directories and retrieve files without authentication.

### 🛡️ Remediation (Two Methods)
1. ✅ Disable directory listing on the web server (Apache `Options -Indexes`).
2. ✅ Restrict access to sensitive directories and ensure default index files are present (`index.html` / `index.php`), backed by proper authentication and authorization.

---

## 🗂️ Challenge 3: Exploit Open SMB Server Shares

### 🎯 Objective
Identify SMB host on `10.5.5.0/24`, enumerate anonymous shares, locate and download the flag file.

### 🧭 Reconnaissance
- Nmap scan for SMB ports:
  - Open SMB host: `10.5.5.14` (ports 139 and 445)

### 🧾 Enumeration
- Listed shares via:
  - `smbclient -L //10.5.5.14 -N`
- Shares discovered:
  - `homes`
  - `workfiles`
  - `print$`
  - `IPC$`
- Anonymous login succeeded. ✅

### ✅ Exploitation and Result
- `workfiles` allowed connection but contained no files.
- `print$` allowed anonymous browsing; flag was located at:
  - Share: `print$`
  - Subdirectory: `other`
  - Filename: `sxij42.txt`
- **Challenge 3 code:** `NWs39691`

### ⚠️ Impact
- Anonymous SMB access enabled unauthorized browsing and file retrieval.
- Sensitive files can be exposed via misconfigured or unnecessary shares.

### 🛡️ Remediation (Two Methods)
1. ✅ Disable anonymous SMB access; require authenticated access and enforce least privilege.
2. ✅ Remove unnecessary shares (including printer driver shares where possible) and apply strict ACLs with auditing enabled.

---

## 🦈 Challenge 4: PCAP Analysis

### 🎯 Objective
Analyze `SA.pcap` to identify target IP, discover accessible directories and files, locate the Challenge 4 code, and extract the Employee ID 0 message/code.

### 📦 Artifact
- PCAP file: `~/Downloads/SA.pcap`

### 🔍 Analysis Summary
- Filtered for HTTP traffic and identified:
  - Client: `10.5.5.1`
  - **Target server:** `10.5.5.11`

### 📁 Directories Revealed by HTTP Requests
Observed request paths in the capture included:
- `/passwords` 
- `/data`
- `/includes`
- `/javascript`
- `/styles`
- `/test`
- `/webservices`

### ✅ File Discovery and Result
1. Opened:
   - `http://10.5.5.11/passwords/`
2. Found:
   - `user_accounts.txt`
   - `http://10.5.5.11/passwords/user_accounts.txt`
3. Employee ID 0 record provided a hint pointing to an XML file in another directory. 🧩
4. Opened:
   - `http://10.5.5.11/data/`
5. Found:
   - `user_accounts.xml`
   - `http://10.5.5.11/data/user_accounts.xml`
6. Employee ID 0 record contained the Challenge 4 code in the `<Signature>` field:
   - **Challenge 4 code:** `21z-1478K`

### ⚠️ Impact
- Sensitive data was accessible over HTTP and via directory listing.
- Cleartext exposure allows anyone with network visibility (or PCAP access) to reconstruct URLs and retrieve sensitive content.

### 🛡️ Remediation (Two Methods to Prevent Cleartext Data Exposure)
1. ✅ Enforce HTTPS (TLS) across all web services; redirect HTTP to HTTPS and use HSTS.
2. ✅ Disable directory listing and restrict access to sensitive directories and files using authentication and proper authorization.

---

## 🏁 Final Flag Codes Summary

- 🧩 Challenge 1: `8748wf8J`
- 📂 Challenge 2: `aWe-4975`
- 🗂️ Challenge 3: `NWs39691`
- 🦈 Challenge 4: `21z-1478K`

---

## ⚖️ Legal and Ethical Notice

This work was performed in an authorized training environment for educational purposes only. Techniques described here must only be used with explicit permission and within defined rules of engagement. ✅
