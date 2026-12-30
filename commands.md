# Commands and Payloads

Listed in the order they appear in the article. The article gives no full Nmap command lines and no Hydra command; the first two entries are options only.

## 1. Version detection option

Probes open ports to identify services and versions.

```text
-sV
```

## 2. Version probe on one port

Runs version detection against port 10121 only.

```text
-sV -p 10121
```

## 3. FTP brute-force detection

Flags more than 10 failed FTP logins per source and user in one minute.

```text
EventID == "FTP_LOGIN_FAILURE"  | summarize Count=count() by SourceIP,
TargetUser, bin(Time, 1m)  | filter Count > 10
```

## 4. Nginx hardening

Removes the version number from Nginx responses. Line breaks were restored from the original article, where settings had been split or had run onto comment lines.

```nginx
# Hide exact web application version paths
server_tokens off;
```

## 5. SSH hardening (`/etc/ssh/sshd_config`)

Limits the key exchange and cipher algorithms. Line breaks were restored from the original article, where settings had been split or had run onto comment lines.

```text
# Enforce modern cryptographic standards
KexAlgorithms curve25519-sha256@libssh.org
Ciphers aes256-gcm@openssh.com,chacha20-poly1305@openssh.com
```
