# Personal High-Performance NAS & Remote Storage Grid
A robust, secure Network Attached Storage (NAS) system built on a Raspberry Pi 5 platform running Debian/Raspberry Pi OS. This project demonstrates hands-on competency in Linux system administration, network architecture, secure tunneling, and storage optimization.

## 📌 Architectural Overview
This system serves as a centralized local storage hub with a secure, zero-config mesh VPN overlay for remote access, utilizing automated network configurations to ensure high availability and data integrity.



### Tech Stack & Core Competencies
* **OS:** Debian-based Raspberry Pi OS (Headless Lite configuration)
* **Networking:** Static IP configuration, Samba (SMB/CIFS), Tailscale Mesh VPN
* **Hardware Platform:** Raspberry Pi 5 (8GB) with external storage media
* **Protocols & Services:** SSH, Systemd, SMB, IPv4 Networking, CGNAT Traversal

---

## 🛠️ Implementation Details

### 1. Storage Configuration & File System Setup
* Configured automated mounting of external storage arrays via Linux `fstab` using persistent `UUID` identifiers to prevent boot-time mounting failures.
* Optimized file system layout to support multi-user network sharing while preserving file permissions across heterogeneous clients (Windows, Linux, macOS).

### 2. Network Sharing via Samba (SMB)
* Deployed and configured a Samba server to provide secure local network storage access.
* Implemented strict user authentication layers, permission masks, and isolated shared directories in the `/etc/samba/smb.conf` layer.

### 3. Secure Remote Access via Tailscale (CGNAT Traversal)
* Implemented a Tailscale mesh VPN overlay to allow encrypted, low-latency access to the NAS from outside the local network.
* Bypassed standard ISP carrier-grade NAT (CGNAT) complexities without the security risks of public port forwarding, using modern WireGuard-based tunneling protocols.

---

## 🚀 Key Technical Challenges & Solutions

### Challenge 1: Resolving File System "Target is Busy" Interrupts During Unmounting
* **Problem:** Attempting to safely unmount storage media or update drive configurations frequently threw a `target is busy` blocking error.
* **Diagnostic & Fix:** Leveraged Linux process tracking utilities (`lsof` and `fuser`) to identify that active terminal sessions or background processes were holding open file descriptors inside the target directory mount points. Resolved by tracking active PIDs, safely navigating out of the directory structure, terminating stale processes, and forcing a clean unmount.

### Challenge 2: Mitigating Boot Loop Failures During Storage Configuration
* **Problem:** Manual low-level bootloader modifications resulted in system instability and critical boot loops.
* **Diagnostic & Fix:** Intercepted fastboot and hardware initialization sequences to diagnose a syntax mapping mismatch where a manual bootloader hex configuration parameter was incorrectly assigned. Corrected the values from a misconfigured hardware state (`0xf164`) back to the required baseline boot configuration parameters (`0xf14`), restoring platform stability and ensuring predictable boot sequences.

---

## 📖 Key Takeaways & Learned Skills
* Deepened practical understanding of Linux directory structures, file systems (`ext4`, `ntfs`), and system permission models (`chmod`/`chown`).
* Mastered network infrastructure troubleshooting, including static routing, local DNS discovery, and cryptographic VPN mesh tunnels.
* Gained experience managing headless edge-computing devices entirely over secure shell (SSH) command interfaces.
