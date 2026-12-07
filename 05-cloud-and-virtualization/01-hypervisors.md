# 01 · Hypervisors & Virtualization

> **Module:** `05-cloud-and-virtualization/01-hypervisors.md`
> **Series:** Cloud & Virtualization → Hypervisors

---

## What Is a Hypervisor?

A **hypervisor** (also called a **Virtual Machine Monitor / VMM**) is software, firmware, or hardware that creates and manages **Virtual Machines (VMs)**, allowing multiple OS instances to share a single physical host while remaining isolated from each other.

---

## Type 1 — Bare-Metal (Native) Hypervisors

Installed **directly on physical hardware** — there is no host OS underneath. The hypervisor IS the operating system layer.

```
┌──────────────┬──────────────┬──────────────┐
│     VM 1     │     VM 2     │     VM 3     │
│  (Windows)   │   (Linux)    │  (FreeBSD)   │
├──────────────┴──────────────┴──────────────┤
│           Type 1 Hypervisor                 │
│     (VMware ESXi / KVM / Hyper-V)           │
├─────────────────────────────────────────────┤
│            Physical Hardware                │
└─────────────────────────────────────────────┘
```

### Examples

| Hypervisor | Vendor | Common Use |
|------------|--------|-----------|
| **VMware ESXi** | Broadcom (VMware) | Enterprise data centres |
| **Microsoft Hyper-V** | Microsoft | Windows Server environments |
| **KVM** (Kernel-based VM) | Linux community | Cloud providers (AWS, GCP use modified KVM) |
| **Xen** | Linux Foundation | AWS (historically), cloud hosting |
| **Proxmox VE** | Proxmox | Open-source enterprise/homelab |

### Security Advantages
- Smallest attack surface — no host OS to compromise
- Hardware-level isolation between VMs
- Supports VM snapshots (point-in-time recovery)

---

## Type 2 — Hosted Hypervisors

Runs **on top of an existing host OS** — the host OS manages hardware resources, and the hypervisor runs as a normal application.

```
┌──────────────┬──────────────┐
│     VM 1     │     VM 2     │
│  (Kali Linux)│  (Windows)   │
├──────────────┴──────────────┤
│      Type 2 Hypervisor       │
│  (VirtualBox / VMware WS)   │
├─────────────────────────────┤
│         Host OS (macOS)     │
├─────────────────────────────┤
│        Physical Hardware    │
└─────────────────────────────┘
```

### Examples

| Hypervisor | Vendor | Common Use |
|------------|--------|-----------|
| **VMware Workstation/Fusion** | Broadcom (VMware) | Security research, enterprise desktops |
| **VirtualBox** | Oracle | Free, cross-platform lab use |
| **Parallels Desktop** | Parallels | macOS + Windows ARM |
| **QEMU** | Open source | Developer/researcher use |

---

## Containers vs. VMs

| Feature | Virtual Machines | Containers |
|---------|-----------------|------------|
| **Isolation** | Full OS per VM (strong) | Shared kernel (weaker) |
| **Size** | GBs | MBs |
| **Boot Time** | Minutes | Seconds |
| **Performance** | Near-native with overhead | Near-native |
| **Use Case** | Full OS isolation, legacy apps | Microservices, DevOps |
| **Technology** | VMware, VirtualBox, KVM | Docker, Podman, containerd |

### Container Security Considerations

- **Container Escape** — Kernel vulnerability allows breakout to host
- **Privileged Containers** — `--privileged` flag removes most isolation
- **Image Security** — Pull only from trusted registries; scan with Trivy/Snyk
- **Namespaces/cgroups** — Linux kernel primitives providing container isolation

---

## Virtualization in Security

| Use Case | Description |
|----------|-------------|
| **Malware Analysis** | Execute malicious samples in isolated VMs (no risk to host) |
| **Penetration Testing** | Run Kali Linux without dual-booting; snapshot before/after |
| **CTF Challenges** | Easily reset environments |
| **Lab Environments** | Simulate multi-server networks on a single machine |
| **SOC Training** | Simulate attack-defence scenarios |

---

## VM Escape Attack

A **VM escape** is a critical attack where code running inside a VM breaks out to the **host hypervisor** or **other VMs**.

- **CVE-2015-3456 (VENOM)** — Floppy disk controller vulnerability in QEMU allowing VM escape
- **CVE-2018-3646 (L1TF/Foreshadow)** — Spectre variant affecting hypervisor isolation

**Mitigations:**
- Keep hypervisors patched
- Disable unused virtual devices
- Enable CPU hardware security features (VT-x, AMD-V isolation features)

---

## 🔗 External References

1. [VMware ESXi Documentation](https://docs.vmware.com/en/VMware-vSphere/index.html)
2. [KVM – Kernel-Based Virtual Machine](https://www.linux-kvm.org/)
3. [NIST SP 800-125 – Guide to Security for Full Virtualization](https://csrc.nist.gov/publications/detail/sp/800-125/final)

---

*Next: [02 · Cloud Storage →](./02-cloud-storage.md)*
