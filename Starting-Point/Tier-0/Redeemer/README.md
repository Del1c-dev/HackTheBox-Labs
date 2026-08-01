# Redeemer

## 📌 Machine Overview
* **OS:** Linux
* **Difficulty:** Very Easy
* **Protocol Focus:** Redis (Remote Dictionary Server)

---

## 🔑 Key Concepts Learned

### What is Redis?
**Redis (Remote Dictionary Server)** is an open-source, in-memory data structure store used as a database, cache, streaming engine, and message broker.

* **Port 6379 (TCP):** The default port used by Redis for client connections.
* **Unauthenticated Access:** A misconfiguration where Redis allows remote connections without requiring a password (`requirepass` directive), exposing sensitive stored data.
* **In-Memory Storage:** Data is kept in RAM for ultra-fast performance, though key-value pairs can be enumerated directly via Redis commands.

---

## 🚀 Exploitation & Methodology

### 1. Reconnaissance & Port Scanning
Scan the target IP using Nmap to identify open ports and services:
```bash
nmap -sV -p 6379 <TARGET_IP>
```
### 2. Service Access & Enumeration
Connect to the Redis server using the official CLI tool:
`redis-cli -h <TARGET_IP>`

Inside the interactive Redis shell:
Inspect Server Information:
`INFO`
Look at the # Keyspace section at the bottom to identify active databases (e.g., db0).

List All Stored Keys:
`KEYS *`

Retrieve the Flag Value:
`GET flag`

🛡️ Remediation & Key Takeaways
**Enforce Authentication: Enable strong password authentication by setting the requirepass parameter in redis.conf.**

**Bind to Localhost: Restrict network access by binding Redis to 127.0.0.1 instead of listening on all interfaces (0.0.0.0), unless remote access is explicitly required.**

**Disable Critical Commands: Rename or disable potentially dangerous commands (such as FLUSHALL or CONFIG) using the rename-command directive to mitigate unauthorized control.**
