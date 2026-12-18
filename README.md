# IKB21403-Lab-Challenge-5-Enumeration-Report
Lab 5 Report
# IKB21403 — Lab Challenge 5 Enumeration Report

## Evidence Inventory
| Challenge | Command | Primary Log | Screenshot |
| :--- | :--- | :--- | :--- |
| Challenge 2 | `nmap -F 10.0.2.4` | `c02_nmap_fast.txt` | ![Challenge 2](WhatsApp%20Image%202026-12-18%20at%206.29.44%20PM.jpeg) |
| Challenge 3 | `nslookup` / `dig` (`A`, `AAAA`, `NS`, `ANY`, `MX`) `example.com` | `c03_dns_records.txt` | ![Challenge 3](WhatsApp%20Image%202026-12-18%20at%206.32.07%20PM.jpeg) |
| Challenge 5 | `ping -c 4 10.0.2.4` | `c05_ttl_fingerprint.txt` | ![Challenge 5](WhatsApp%20Image%202026-12-18%20at%206.32.40%20PM.jpeg) |
| Challenge 9 | `nc -w 3 10.0.2.4 21` | `c09_ftp_banner.txt` | ![Challenge 9](WhatsApp%20Image%202026-12-18%20at%206.33.20%20PM.jpeg) |
| Challenge 10 | `ftp -n 10.0.2.4` (`user anonymous`, `pass anonymous`, `ls -la`) | `c10_ftp_anon.txt` | ![Challenge 10](WhatsApp%20Image%202026-12-18%20at%206.34.40%20PM.jpeg) |
| Challenge 11 | `nmap --script smb-os-discovery,smb-enum-users -p445 10.0.2.4` | `c11_smb_nse.txt` | ![Challenge 11](WhatsApp%20Image%202026-12-18%20at%206.35.32%20PM.jpeg) |
| Challenge 12 | `enum4linux -a 10.0.2.4` | `c12_enum4linux.txt` | ![Challenge 12](WhatsApp%20Image%202026-12-18%20at%206.37.17%20PM.jpeg) |
| Challenge 13 | `showmount -e 10.0.2.4` | `c13_nfs_exports.txt` | ![Challenge 13](WhatsApp%20Image%202026-12-18%20at%206.37.48%20PM.jpeg) |
| Challenge 16 | `nmap -sV 10.0.2.4` | `c16_nmap_versions.txt` | ![Challenge 16](WhatsApp%20Image%202026-12-18%20at%206.40.06%20PM.jpeg) |
| Challenge 17 | `sudo nmap -O 10.0.2.4` | `c17_nmap_os.txt` | ![Challenge 17](WhatsApp%20Image%202026-12-18%20at%206.40.59%20PM.jpeg) |

## Findings, Evidence & Limitations by Challenge

### 1. Challenge 2 — Fast Nmap Scan
* **Findings:** 18/100 open ports (`21`, `22`, `23`, `25`, `53`, `80`, `111`, `139`, `445`, `513`, `514`, `2049`, `2121`, `3306`, `5432`, `5900`, `6000`, `8009`).
* **Limitations:** Top-100 scan only; no version or OS verification.
* **Evidence:** ![Challenge 2 Fast Nmap Scan](WhatsApp%20Image%202026-12-18%20at%206.29.44%20PM.jpeg)

### 2. Challenge 3 — DNS Records
* **Findings:** `example.com` resolved to `A` (`172.66.147.243`, `104.20.23.154`), `AAAA` (`2606:4700:10::6814:179a`, `2606:4700:10::ac42:93f3`), `NS` (`elliott.ns.cloudflare.com.`, `hera.ns.cloudflare.com.`), null `MX` (`0 .`), and `ANY`/DNSSEC records via `192.168.1.254`.
* **Limitations:** Public cached resolver rather than an internal lab zone.
* **Evidence:** ![Challenge 3 DNS Records](WhatsApp%20Image%202026-12-18%20at%206.32.07%20PM.jpeg)

### 3. Challenge 5 — TTL Fingerprinting
* **Findings:** `ttl=64` across 4 ICMP replies (0% loss, avg `0.876 ms`), indicating Linux/Unix.
* **Limitations:** Heuristic metric affected by hops or firewall/OS overrides.
* **Evidence:** ![Challenge 5 TTL Fingerprinting](WhatsApp%20Image%202026-12-18%20at%206.32.40%20PM.jpeg)

### 4. Challenge 9 — FTP Banner
* **Findings:** `220 (vsFTPd 2.3.4)`.
* **Limitations:** Passive greeting can be spoofed or disabled.
* **Evidence:** ![Challenge 9 FTP Banner](WhatsApp%20Image%202026-12-18%20at%206.33.20%20PM.jpeg)

### 5. Challenge 10 — Anonymous FTP
* **Findings:** Listed root directory (`.` and `..`, `drwxr-xr-x`, `0:65534`).
* **Limitations:** Output lacked explicit `230` banner echo and showed a `passive` usage hint; does not prove write access.
* **Evidence:** ![Challenge 10 Anonymous FTP](WhatsApp%20Image%202026-12-18%20at%206.34.40%20PM.jpeg)

### 6. Challenge 11 — SMB NSE Enumeration
* **Findings:** `Unix (Samba 3.0.20-Debian)`, `metasploitable.localdomain`, `WORKGROUP`; `smb-enum-users` returned empty.
* **Limitations:** Unauthenticated user script yielded no entries on this Samba build.
* **Evidence:** ![Challenge 11 SMB NSE Enumeration](WhatsApp%20Image%202026-12-18%20at%206.35.32%20PM.jpeg)

### 7. Challenge 12 — Enum4linux
* **Findings:** Null session allowed; shares `print$`, `tmp` (accessible), `opt`, `IPC$`, `ADMIN$`; local/RID users including `root`, `msfadmin`, `user`; weak password policy reported.
* **Limitations:** `smbclient` OS query errored, NetBIOS MAC showed `00-00-00-00-00-00`, group memberships were empty.
* **Evidence:** ![Challenge 12 Enum4linux](WhatsApp%20Image%202026-12-18%20at%206.37.17%20PM.jpeg)

### 8. Challenge 13 — NFS Exports
* **Findings:** Advertised `/ *`.
* **Limitations:** Shows advertised exports only, not mountability or `root_squash`/firewall enforcement.
* **Evidence:** ![Challenge 13 NFS Exports](WhatsApp%20Image%202026-12-18%20at%206.37.48%20PM.jpeg)

### 9. Challenge 16 — Version Detection
* **Findings:** 23/1,000 open ports fingerprinted (`vsftpd 2.3.4`, `OpenSSH 4.7p1 Debian 8ubuntu1`, `ISC BIND 9.4.2`, `Apache httpd 2.2.8`, `Samba smbd 3.X - 4.X`, `Metasploitable root shell` on `1524/tcp`, `ProFTPD 1.3.1`, `MySQL 5.0.51a-3ubuntu5`, `PostgreSQL DB 8.3.0 - 8.3.7`, `UnrealIRCd`, `Apache Tomcat/Coyote JSP engine 1.1`).
* **Limitations:** Probe heuristics (`514/tcp` `tcpwrapped`, grouped Samba range); no UDP or kernel-build confirmation.
* **Evidence:** ![Challenge 16 Nmap Version Detection](WhatsApp%20Image%202026-12-18%20at%206.40.06%20PM.jpeg)

### 10. Challenge 17 — OS Detection
* **Findings:** `No exact OS matches`, 1 hop, raw TCP/IP fingerprint with `T=40` (TTL 64) responses.
* **Limitations:** Stack-matching misses older/virtualized targets and requires `sudo`.
* **Evidence:** ![Challenge 17 Nmap OS Detection](WhatsApp%20Image%202026-12-18%20at%206.40.59%20PM.jpeg)

## Overall Limitations & Analysis
* Enumeration only maps exposure and configuration weaknesses; it does not prove exploitation or impact.
* VirtualBox NAT Network isolation and DHCP leases can complicate reachability or fingerprinting compared to bridged/host-only lab topologies.
* Screenshots were captured on Windows and transferred via personal WhatsApp as `.jpeg` files; if you upload them into a `screenshots/` subfolder instead of next to `README.md`, prefix each link above with `screenshots/`.[cite: 1, 2, 3, 4, 5, 6, 7, 8, 9, 10]
