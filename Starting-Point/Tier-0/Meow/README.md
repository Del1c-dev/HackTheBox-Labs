# 🐱 Meow - Hack The Box Write-up

- **Platform:** Hack The Box
- **Track:** Starting Point (Tier 0)
- **OS:** Linux
- **Difficulty:** Very Easy
- **Key Concepts:** Telnet, Unauthenticated Access, Network Reconnaissance

---

## 1. 🔍 Reconnaissance (Nmap Scan)

`Nmap` is a network scanning tool used to discover active hosts and open ports. It is rarely used alone, as flags are appended to extract specific service details.

```bash
nmap -sC -sV <TARGET_IP>

Applied Flag Breakdown:

-sC: Runs a set of default scripts to automatically gather basic service information.

-sV: Probes open ports to determine the exact software and version running.
```
## 2. 🌐 Network Connection (Telnet)

- **Telnet:** An legacy network protocol (and CLI tool) used for text-based communication over TCP networks (default port **23**).
- **Key Vulnerability:** Telnet transmits all data—including credentials—in **plaintext** without encryption.

### Session Credentials Used:
- **Username:** `root`
- **Password:** *(Left empty / Enter)*

**Connection command:**
```bash
telnet <TARGET_IP> 23
```
## 3. 🚩 Exploitation & Flag Retrieval
After successfully establishing a Telnet session with the root account, the following commands were executed to locate and inspect the 32-character flag:
```bash
# Navigate to the root directory
cd /root

# List all directory contents, including hidden files
ls -la

# Output the contents of the target text file
cat flag.txt
```
Flag: HTB{************************} (Redacted in accordance with HTB guidelines)

## 🛡️ Key Takeaways & Security Remediation
- **Deprecate Unencrypted Protocols: Telnet should be completely phased out due to its lack of encryption and replaced with SSH (Secure Shell).**

- **Harden Privileged Accounts: High-privilege accounts like root must never allow blank passwords, nor should they be exposed over remote channels without strong authentication mechanisms.**
