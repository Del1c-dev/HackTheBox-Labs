# 🦌 Fawn - Hack The Box Write-up

- **Platform:** Hack The Box
- **Track:** Starting Point (Tier 0)
- **OS:** Linux
- **Difficulty:** Very Easy
- **Key Concepts:** FTP, Anonymous Authentication, Reconnaissance, File Transfer & Enumeration

---

## 💡 Methodology & Protocol Overview

In this lab, we encounter **FTP (File Transfer Protocol)** running on its default port (**21**). FTP is a standard protocol used for transferring files between a client and a server.

Port 21 is often one of the primary entry points during a penetration test because developers and system administrators frequently misconfigure permissions or leave sensitive data exposed on FTP shares.

### 🎯 Key Objectives When Enumerating FTP:
1. **Anonymous Access:** Is `anonymous` login allowed without valid credentials?
2. **Data Exposure:** Are there sensitive files available (e.g., `config` files, scripts, backups, `.txt` notes, SSH keys)?
3. **Arbitrary File Upload:** Can we upload files to the server (e.g., a *reverse shell* or *webshell* if FTP shares a path with a web server)?
4. **Service Vulnerabilities:** What specific version of FTP software is running, and are there known exploits/CVEs for it?

---

## 1. 🔍 Reconnaissance (Nmap Scan)

We start with an Nmap scan targeting port 21 to gather service details efficiently:

```bash
nmap -sC -sV -p 21 <TARGET_IP>
```
Applied Flag Breakdown:

-sC: Runs default Nmap scripts (automatically tests for anonymous FTP access).

-sV: Detects service version details.

-p 21: Restricts the scan to port 21 to save time.

2. 🌐 Connection & Unauthenticated Access
If the scan confirms that Anonymous FTP login allowed is active, we attempt to connect:

ftp <TARGET_IP>

Credentials Used:
Username: anonymous

Password: (Left blank / Press Enter)

3. 🚩 Exploitation & Command Reference
Once authenticated, we use interactive FTP commands to enumerate directories and retrieve target files:

| Command | Description |
| :--- | :--- |
| `ls` / `dir` | Lists files and directories in the current folder. |
| `ls -la` | Lists all contents, including hidden files (e.g., `.bash_history`, `.ssh`). |
| `cd <dir>` | Changes the remote directory. |
| `pwd` | Displays the current working directory path on the remote server. |
| `get <file>` | **Downloads** a specific file from the FTP server to your local machine. |
| `mget *` | **Downloads multiple** files at once from the current directory. |
| `put <file>` | **Uploads** a local file onto the remote FTP server. |
| `status` | Displays the current session status and transfer modes. |
| `passive` | Toggles between **Active** and **Passive** transfer modes (useful if `ls` hangs due to firewall rules). |
| `exit` / `quit` | Closes the FTP session and exits back to terminal. |

### Flag Retrieval:

```bash
# Download the target flag to your local machine
get flag.txt

# Exit FTP
exit

# Read the flag content locally
cat flag.txt
```
Flag: HTB{********************************} (Redacted in accordance with HTB guidelines)

##🛡️ Key Takeaways & Security Remediation
-**Disable Anonymous Access: Set anonymous_enable=NO in the FTP configuration file (e.g., vsftpd.conf) to prevent unauthenticated logins.**

-**Restrict File Permissions: Apply strict Read/Write permissions and never host configuration, credential, or backup files on public shares.**

-**Use Encrypted File Transfer: Replace unencrypted FTP with secure alternatives like SFTP (SSH File Transfer Protocol) or FTPS (FTP over TLS/SSL) to protect data in transit.**

