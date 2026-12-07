# 02 · Operating Systems

> **Module:** `01-fundamentals/02-operating-systems.md`
> **Series:** Fundamentals → Operating Systems

---

## Why OS Knowledge Is Critical

Every attack and every defence ultimately lives on an operating system. Understanding how OS components work—process scheduling, memory management, file systems, and privilege rings—enables both exploitation and hardening.

---

## Windows Internals

### Architecture Layers

```
┌──────────────────────────────────────┐
│          User-Mode Applications      │
│  (Win32 apps, .NET apps, Services)   │
├──────────────────────────────────────┤
│          Windows Subsystems          │
│  (Win32, POSIX, WoW64)               │
├──────────────────────────────────────┤
│          Executive / Kernel          │
│  (I/O Manager, Mem Mgr, Sec Monitor) │
├──────────────────────────────────────┤
│          Hardware Abstraction Layer  │
│  (HAL)                               │
└──────────────────────────────────────┘
```

### Key Components

| Component | Description |
|-----------|-------------|
| **LSASS** | Local Security Authority Subsystem Service — handles authentication and credential storage (high-value target for `mimikatz`) |
| **SAM** | Security Account Manager — stores local user password hashes |
| **Registry** | Hierarchical configuration database (HKLM, HKCU, etc.) |
| **WinAPI** | Interface for applications to interact with the OS kernel |
| **Token** | Object describing a process's security context (privileges, groups) |
| **ACL** | Access Control List — defines permissions on objects |

### Sysinternals Suite (Key Tools)

| Tool | Use |
|------|-----|
| `Process Explorer` | Advanced task manager, shows DLLs, handles, and parent-child trees |
| `Autoruns` | Shows all auto-starting programs (malware persistence detection) |
| `TCPView` | Real-time network connections per process |
| `ProcMon` | File, registry, and network activity monitor |
| `PsExec` | Remote process execution — commonly used in lateral movement |

---

## Linux Fundamentals

### Core Directory Structure

```
/
├── bin/     — Essential binaries (ls, cp, mv)
├── sbin/    — System binaries (iptables, fdisk)
├── etc/     — Configuration files
├── home/    — User home directories
├── var/     — Variable data (logs, spool)
├── tmp/     — Temporary files (world-writable — security risk)
├── proc/    — Virtual filesystem (running process info)
└── root/    — Root user home
```

### Essential Commands for Security

```bash
# Process and network analysis
ps aux                    # List all running processes
netstat -tulpn            # Show listening ports
ss -antp                  # Modern replacement for netstat
lsof -i :80               # Which process is using port 80?

# File permissions
chmod 700 script.sh       # rwx for owner only
chown root:root file      # Set owner to root
ls -la /etc/passwd        # Check sensitive file permissions

# Log analysis
tail -f /var/log/auth.log      # Live SSH/auth events
grep "Failed password" /var/log/auth.log  # Brute-force detection
journalctl -xe             # Systemd journal errors

# User management
id                        # Show current user and groups
sudo -l                   # List sudo privileges (PrivEsc recon)
cat /etc/shadow           # Hashed passwords (root only)
```

### Linux File Permissions

```
-rwxr-xr--  1  owner  group  size  date  file
 |||||||||||
 ||||||||||└── Other: read only (r--)
 |||||||└───── Group: read + execute (r-x)
 ||||└──────── Owner: read + write + execute (rwx)
 |└─────────── File type (- = file, d = directory, l = symlink)
```

---

## OS Hardening Principles

| Area | Hardening Action |
|------|-----------------|
| **Accounts** | Disable default accounts, enforce MFA, apply least privilege |
| **Services** | Disable unused services (attack surface reduction) |
| **Patching** | Apply OS and software patches promptly |
| **Firewall** | Enable host-based firewall (`iptables`/`ufw`/Windows Firewall) |
| **Logging** | Enable audit logging (Syslog, Event Viewer, Auditd) |
| **Encryption** | Encrypt disks (BitLocker/LUKS), enforce TLS for services |
| **CIS Benchmarks** | Apply Center for Internet Security hardening guides |

---

## Windows vs. Linux — Security Comparison

| Feature | Windows | Linux |
|---------|---------|-------|
| Default Admin | Administrator | root |
| Privilege Escalation | UAC (User Account Control) | sudo |
| Access Control | DACL/SACL (ACEs) | POSIX permissions + SELinux/AppArmor |
| Logging | Event Viewer, ETW | Syslog, Auditd, journald |
| Common Shells | cmd.exe, PowerShell | bash, sh, zsh, fish |

---

## 🔗 External References

1. [Windows Internals (Microsoft Docs)](https://learn.microsoft.com/en-us/sysinternals/)
2. [Linux Hardening Guide – CIS Benchmarks](https://www.cisecurity.org/cis-benchmarks)
3. [The Linux Command Line – William Shotts (Free)](https://linuxcommand.org/tlcl.php)

---

*← [01 · Overview](./01-overview.md) | Next: [03 · Programming Basics →](./03-programming-basics.md)*
