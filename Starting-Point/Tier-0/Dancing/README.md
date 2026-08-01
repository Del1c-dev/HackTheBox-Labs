# Dancing

## 📌 Machine Overview
* **OS:** Windows
* **Difficulty:** Very Easy
* **Protocol Focus:** SMB (Server Message Block)

---

## 📚 Key Concepts Learned

### What is SMB?
**SMB (Server Message Block)** is a network protocol primarily used in Windows environments for sharing files, printers, and serial ports between computers, as well as for Inter-Process Communication (IPC).
* **Port 445 (TCP):** The modern standard for SMB running directly over TCP/IP.

### Essential SMB Terminology
* **Shares:** Directories on the server exposed to the network.
  * `C$` – Root drive (Requires Administrator privileges).
  * `ADMIN$` – System directory (`C:\Windows`).
  * `IPC$` – Inter-Process Communication (Used for process communication, often allows anonymous reconnaissance).
  * **Custom Shares:** User/Admin created folders (e.g., `WorkShares`, `Public`, `Shared`).
* **NULL Session (Anonymous Access):** A configuration where the server allows connecting without a username/password or with empty credentials.
* **Dialects:** SMBv1 (Legacy/Vulnerable), SMBv2, SMBv3.

---

## 🚀 Exploitation & Methodology

### 1. Reconnaissance & Share Enumeration
After discovering open port `445` via Nmap, the main goal is to enumerate accessible SMB shares using an anonymous connection (NULL session).

List available shares without a password (`-N` flag):
```bash
smbclient -L //<TARGET_IP>/ -N
```

### 2. Accessing the Target Share
Once custom shares are identified, connect to the specific share (e.g., WorkShares) using anonymous access:
```bash
smbclient //<TARGET_IP>/WorkShares -N
```

### 3. File Retrieval & Flag Capture
Inside the SMB interactive shell:

1.List contents of directories:
  `ls`
Navigate into folders (e.g., James.P or Amy.J) and locate the flag file (flag.txt).

Download the flag to the local attacking machine:
  `get flag.txt`
  
Exit the SMB shell:
  `exit`
  
### 4.Reading the Flag:
Display the flag contents locally:
  `cat flag.txt`

🛡️ Remediation & Key Takeaways
**Disable Anonymous Access: Restrict NULL sessions by configuring SMB to enforce mandatory authentication.**

**Access Control: Ensure sensitive shares have strict NTFS and Share permissions, avoiding public or anonymous access to internal user directories.**
