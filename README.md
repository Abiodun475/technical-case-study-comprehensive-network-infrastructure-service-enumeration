# Technical Case Study: Comprehensive Network Infrastructure & Service Enumeration

> **Legal disclaimer:** This project and accompanying documentation are intended strictly for educational and authorized security research purposes within controlled, isolated lab environments. No real-world enterprise infrastructure or production systems were targeted. All sensitive data, network parameters, and machine identifiers have been completely sanitized or redacted. This content is provided to demonstrate network scanning methodologies, service version verification, and defensive mitigation planning for learning purposes only.

## Overview

An assessment of the exposed attack surface of a simulated enterprise host through network reconnaissance, service fingerprinting, and vulnerability validation. Services including SSH, SMB, HTTP, and FTP were identified, along with information disclosure risks, plaintext service exposure, and weak protection against automated authentication attacks.

**Overall risk level:** High (plaintext authentication exposure and verbose banners).

## Objectives

- Map perimeter visibility.
- Validate service vulnerabilities.
- Identify configuration gaps.

## Tools and Environment

| Item | Detail |
|---|---|
| Target | `<TARGET_IP>` |
| Environment | Simulated corporate enterprise subnet |
| Port range | Full TCP range (1-65535) |
| Tools | Nmap (including the Nmap Scripting Engine), Hydra, browser developer tools |

## Method

The target IP address and lab flags are replaced with placeholders. Commands are collected in [commands.md](commands.md).

### 1. Attack surface mapping: SYN stealth scan

A SYN stealth scan of the common 1,000 ports mapped listening sockets and started traceroute diagnostics. It found five open ports:

| Port | Service |
|---|---|
| 22/TCP | SSH |
| 80/TCP | HTTP web server |
| 139/TCP | NetBIOS Session Service |
| 445/TCP | Microsoft-DS / SMB file sharing |
| 8081/TCP | HTTP gateway running Node.js Express |

### 2. Full-range port audit

A default scan covers only the top 1,000 ports and can miss services moved elsewhere. Scanning all 65,535 TCP ports found two more:

| Port | Service |
|---|---|
| 10001/TCP | Reported by Nmap as `scp-config?` (unconfirmed guess) |
| 10121/TCP | Unidentified at this stage |

### 3. Service fingerprinting

Version detection (`-sV`) was run against the discovered services:

```text
PORT      STATE SERVICE     VERSION
22/tcp    open  ssh         OpenSSH 8.2p1 Ubuntu 4ubuntu0.11 (protocol 2.0)
|_ssh-hostkey: SSH-2.0-OpenSSH_8.2p1 <FLAG>
80/tcp    open  http        <FLAG>
139/tcp   open  netbios-ssn Samba smbd 4.6.2
445/tcp   open  netbios-ssn Samba smbd 4.6.2
8081/tcp  open  http        Node.js Express middleware
10001/tcp open  scp-config?
```

A probe of the highest open port then identified the unknown service as **vsftpd 3.0.5**:

```text
-sV -p 10121
```

### 4. Web source audit

The page on port 8081 was inspected with developer tools. Its instructions showed that an internal Intrusion Detection System (IDS) was calculating the velocity and detection probability of incoming scans.

### 5. Authentication audit

A baseline dictionary attack was run with Hydra against vsftpd on port 10121. Parallel login attempts (maximum 16 tasks per server) ran without triggering any blocking or rate limiting.

## Results

| Finding | Severity | Impact |
|---|---|---|
| Plaintext authentication interception (vsftpd) | High | Credentials can be harvested by passive network sniffing. |
| Verbose service version disclosure (SSH, web, SMB) | Medium | Helps attackers target known vulnerabilities precisely. |
| FTP service on a non-standard port | Medium | Obscurity fails against full-range port scans. |
| Missing brute-force protection | Medium | Dictionary attacks can continue without blocking. |

### Business impact

- **Exploitation:** exact software versions let attackers match services to public exploits quickly.
- **Credential interception:** logins on port 10121 can be read from network traffic by a local adversary.
- **Password spraying:** without rate limiting, attackers can keep guessing without alerts or lockouts.

## Detection Opportunities

- **Full port scans (firewall/IDS logs):** one source IP attempting many sequential destination ports in a short window. Also inbound HTTP requests with an Nmap Scripting Engine User-Agent.
- **Brute force (authentication/vsftpd logs):** many failed logins from one source IP in rapid succession:

```text
EventID == "FTP_LOGIN_FAILURE"  | summarize Count=count() by SourceIP,
TargetUser, bin(Time, 1m)  | filter Count > 10
```

- **Service enumeration (NIDS):** many fast connections that send version probes without completing normal application interactions.

## Remediation

**Hide server versions** (Nginx):

```nginx
# Hide exact web application version paths
server_tokens off;
```

**Restrict access:** default-deny unrequested incoming traffic, close non-essential ports, and put SSH behind a VPN or bastion host.

**Retire cleartext FTP:** disable the daemon on port 10121 and use SFTP or `scp`.

**Rate limit:** use a tool such as fail2ban to block source IPs with repeated authentication failures.

**Harden SSH** (`/etc/ssh/sshd_config`):

```text
# Enforce modern cryptographic standards
KexAlgorithms curve25519-sha256@libssh.org
Ciphers aes256-gcm@openssh.com,chacha20-poly1305@openssh.com
```

Line breaks were restored from the original article, where settings had been split or had run onto comment lines.

## Lessons Learned

- **Obscurity is not security:** moving FTP to port 10121 adds no cryptographic protection and does not stop full-range scans.
- **Default verbosity helps attackers:** exposed software builds give them a technical roadmap.
- **Detection needs active defense:** IDS logs should be tied to automated blocking.

## Original Article

[Technical Case Study: Comprehensive Network Infrastructure & Service Enumeration](https://medium.com/@abiodun475/technical-case-study-comprehensive-network-infrastructure-service-enumeration-b59984edb55d)
