# it-learning-notes-

# 🖥️ Ultimate IT Knowledge Base & Learning Notes

Welcome to the centralized IT Knowledge Base. This single-page repository serves as a professional reference documentation hub covering core Information Technology concepts, networking fundamentals, system administration blueprints, and hardware diagnostics.

---

## Table of Contents
* [1. Networking Basics](#1-networking-basics)
* [2. IP Addressing Notes](#2-ip-addressing-notes)
* [3. Domain Name System (DNS)](#3-domain-name-system-dns)
* [4. Windows Troubleshooting Notes](#4-windows-troubleshooting-notes)
* [5. Core Hardware Basics](#5-core-hardware-basics)
* [6. Operating Systems (OS) Notes](#6-operating-systems-os-notes)

---

## 1. Networking Basics

### The OSI Model (Open Systems Interconnection)
The OSI model standardizes network communication into 7 distinct layers.

| Layer | Name | Data Unit | Function / Protocol |
| :--- | :--- | :--- | :--- |
| **7** | Application | Data | HTTP, FTP, SMTP, SSH (User Interface) |
| **6** | Presentation | Data | Encryption, Compression, JPEG, ASCII |
| **5** | Session | Data | Synch & send to port (RPC, NetBIOS) |
| **4** | Transport | Segment | End-to-end connections (TCP, UDP) |
| **3** | Network | Packet | Logical addressing & Routing (IP, ICMP) |
| **2** | Data Link | Frame | Physical addressing (MAC, Switches) |
| **1** | Physical | Bits | Cables, Hubs, Fiber Optics, Electrical signals |

### Core Network Devices
* **Hub:** Legacy Layer 1 device. Broadcasts data to all ports (high collision domain).
* **Switch:** Layer 2 device. Uses a **MAC Address Table** to forward data intelligently to specific destination ports.
* **Router:** Layer 3 device. Connects different networks/subnets and routes packets based on **IP Addresses**.

> 💡 **Pro-Tip:** A router stops a broadcast domain, whereas a switch breaks up collision domains.

---

## 2. IP Addressing Notes

### IPv4 vs IPv6
* **IPv4:** 32-bit address space, written in dotted-decimal format (e.g., `192.168.1.1`). Offers ~4.3 billion addresses.
* **IPv6:** 128-bit address space, written in hexadecimal format (e.g., `2001:db8::ff00:42:8329`).

### IPv4 Classes & Private Ranges
Private IP addresses are non-routable on the public internet (reserved for local networks).

| Class | Default Subnet Mask | IP Range | Private IP Range |
| :--- | :--- | :--- | :--- |
| **Class A** | 255.0.0.0 (`/8`) | 1.0.0.0 – 126.255.255.255 | `10.0.0.0 – 10.255.255.255` |
| **Class B** | 255.255.0.0 (`/16`) | 128.0.0.0 – 191.255.255.255 | `172.16.0.0 – 172.31.255.255` |
| **Class C** | 255.255.255.0 (`/24`) | 192.0.0.0 – 223.255.255.255 | `192.168.0.0 – 192.168.255.255` |

### Special IP Addresses
* **Loopback Address:** `127.0.0.1` (Used to test the local network interface card).
* **APIPA (Automatic Private IP Addressing):** `169.254.0.0 – 169.254.255.255`. If a device cannot reach the DHCP server, Windows self-assigns an APIPA address.

---

## 3. Domain Name System (DNS)

DNS acts as the "Phonebook of the Internet," translating human-readable domain names (e.g., `google.com`) into machine-readable IP addresses.

### The DNS Resolution Process
1. **DNS Recursor:** Usually managed by your ISP. Acts as the middleman.
2. **Root Nameserver:** Directs the query to the correct TLD server based on extension (`.com`, `.org`).
3. **TLD Nameserver:** Points the query to the domain's Authoritative Nameserver.
4. **Authoritative Nameserver:** Holds the actual DNS records and returns the IP address.

### Common DNS Record Types
* **A Record:** Maps a hostname to an IPv4 address.
* **AAAA Record:** Maps a hostname to an IPv6 address.
* **CNAME (Canonical Name):** Alias of one domain name to another.
* **MX Record (Mail Exchanger):** Specifies the mail servers responsible for receiving email.
* **TXT Record:** Holds text notes (crucial for SPF, DKIM, and domain verification).

---

## 4. Windows Troubleshooting Notes

### Essential Command Line Utilities
Run these via administrative Command Prompt (`cmd`):
* `ipconfig /release` & `ipconfig /renew` — Forces the client to drop and request a new IP from DHCP.
* `ipconfig /flushdns` — Purges the local DNS resolver cache.
* `sfc /scannow` — System File Checker. Scans and repairs corrupted Windows system files.
* `DISM /Online /Cleanup-Image /RestoreHealth` — Repairs underlying Windows system image corruptions.
* `chkdsk /f /r` — Checks hard drive for file system integrity errors and bad physical sectors.

### Resolving the Blue Screen of Death (BSOD)
1. **Analyze Dump Files:** Use *BlueScreenView* or *WinDbg* to locate the driver causing the crash (e.g., `nvlddmkm.sys`).
2. **Boot into Safe Mode:** Disables third-party startup apps and drivers to isolate system integrity.
3. **Check Event Viewer:** Navigate to `Windows Logs -> System` and filter by **Critical/Error** events.

---

## 5. Core Hardware Basics

### Internal Components
* **CPU (Central Processing Unit):** The brain of the computer. Performance measured in Clock Speed (GHz) and Cores.
* **RAM (Random Access Memory):** Volatile temporary storage. Cleared on power loss.
* **Motherboard:** The main printed circuit board (PCB) connecting all components.

### Storage Architectures: HDD vs. SSD
* **HDD (Hard Disk Drive):** Mechanical spinning platters. Slower read/write speeds but low cost.
* **SSD (Solid State Drive):** Non-volatile flash memory. No moving parts.
  * *SATA SSD:* Uses standard SATA data cables (~550 MB/s limits).
  * *NVMe M.2 SSD:* Plugs directly into PCIe lanes (Can exceed 7000 MB/s).

### RAID Configurations
* **RAID 0 (Striping):** Splits data across drives. Fast performance, **No fault tolerance**.
* **RAID 1 (Mirroring):** Duplicates data. **Excellent redundancy**, cuts capacity in half.
* **RAID 5 (Striping with Parity):** Minimum 3 drives. Can survive 1 drive failure without losing data.

---

##  6. Operating Systems (OS) Notes

### The Kernel
The core component of an OS that acts as a bridge between applications and hardware.
* **Monolithic Kernel:** Entire OS runs in kernel space (e.g., Linux). Highly efficient.
* **Microkernel:** Only essential services run in kernel space (e.g., macOS Mach). Highly stable.

### Process Management
* **Process:** An executing instance of a program with its own allocated memory space.
* **Thread:** A subset or lightweight path of execution within a single process.
* **Deadlock:** A state where two or more processes are unable to proceed because each is waiting for the other to release a resource.

### File System Comparison
* **NTFS:** Default for modern Windows. Supports file permissions (ACLs), journaling, and encryption.
* **FAT32 / exFAT:** Cross-platform. FAT32 has a strict **4 GB file size limit**, which exFAT removes.
* **ext4:** The standard file system for most modern Linux distributions.
