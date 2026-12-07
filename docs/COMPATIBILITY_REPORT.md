# CRAX Compatibility & Platform Support Report

**CRAX Systems Programming Language**  
*Motto: Control, Lightness, Security*  
*Target: Linux x86_64*

---

## 1. Operating System & Kernel Compatibility

CRAX Networking is targeted specifically for native Linux on `x86_64` (AMD64) architecture:
- **Kernel Versions**: Linux 3.10 through Linux 6.x+ (Verified on Linux 6.6.137+).
- **ABI Standard**: System V AMD64 ABI.
- **C Standard Library Compatibility**: 
  - `glibc` 2.17+ (Ubuntu, Debian, RHEL, CentOS, Fedora, Arch Linux)
  - `musl` libc 1.2+ (Alpine Linux static binaries supported)
- **Direct System Calls**: Uses standard POSIX network interfaces (`sys/socket.h`, `netinet/in.h`, `netinet/tcp.h`, `arpa/inet.h`, `fcntl.h`, `poll.h`, `ifaddrs.h`).

---

## 2. Cryptographic Engine & TLS Library

- **OpenSSL Compatibility**: Compatible with OpenSSL 1.1.1, OpenSSL 3.0.x, OpenSSL 3.1.x, OpenSSL 3.2.x, and LibreSSL.
- **TLS Version Support**: TLS 1.2 and TLS 1.3 default.

---

## 3. Package & Toolchain Distribution Compatibility

- **Debian / Ubuntu Package**: `/home/user/crax_1.0.0_amd64.deb` (`dpkg -i crax_1.0.0_amd64.deb`)
- **Standalone Tarball / Zip**: `/home/user/crax_v0_production.zip`
- **Native Binary Path**: `/home/user/crax/bin/crax` (Installable to `/usr/local/bin/crax`)
- **Standard Library Include Root**: `/usr/local/lib/crax/standard_library/` and local repository relative paths.
