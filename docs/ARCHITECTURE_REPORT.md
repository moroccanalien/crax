# CRAX Networking Architecture & System Design Report

**CRAX Systems Programming Language**  
*Motto: Control, Lightness, Security*  
*Target Architecture: Linux x86_64 (Native Machine Code / Zero Runtime)*  
*License: Proprietary (All Rights Reserved)*

---

## 1. Executive Summary & Design Philosophy

The CRAX Networking Library Ecosystem is engineered from the ground up to provide systems developers with deterministic, high-throughput, low-latency, and cryptographically secure communication primitives. Adhering to the core CRAX motto—**Control, Lightness, Security**—the entire networking subsystem eliminates runtime garbage collection overhead, VM abstraction layers, and hidden allocations.

```
+--------------------------------------------------------------------+
|                   CRAX Application Layer                           |
|       (Microservices, Web Automation, Proxies, Telemetry)          |
+--------------------------------------------------------------------+
                                   |
                                   v
+--------------------------------------------------------------------+
|                   High-Level Protocol Libraries                    |
|   crax-https   crax-http   crax-websocket   crax-dns   crax-proxy  |
+--------------------------------------------------------------------+
                                   |
                                   v
+--------------------------------------------------------------------+
|               Transport & Security Boundary Layer                  |
|     crax-tls       crax-cert       crax-crypto       crax-auth     |
+--------------------------------------------------------------------+
                                   |
                                   v
+--------------------------------------------------------------------+
|               Core Socket & Diagnostics Abstraction                |
|      crax-tcp        crax-udp        crax-socket      crax-net     |
|                   crax-packet       crax-netdiag                   |
+--------------------------------------------------------------------+
                                   |
                                   v
+--------------------------------------------------------------------+
|          CRAX Platform Abstraction Layer (PAL - C11/POSIX)         |
|   (Direct Linux Syscalls, OpenSSL TLS Engine, CSPRNG Entropy)     |
+--------------------------------------------------------------------+
                                   |
                                   v
+--------------------------------------------------------------------+
|              Linux Kernel x86_64 ABI & Hardware NIC                |
+--------------------------------------------------------------------+
```

---

## 2. Modular Architecture & Dependency Graph

Every networking module in CRAX is packaged as a standalone, locally resolvable `.crx` package within the `standard_library/` tree:

| Package Slug | Description | Core Dependencies |
| :--- | :--- | :--- |
| `crax-net` | Core networking enums, IP models, and address validation | None (Foundation) |
| `crax-socket` | Low-level POSIX socket lifecycle and options manipulation | `crax-net` |
| `crax-tcp` | Stream client & multi-client TCP listener abstractions | `crax-socket` |
| `crax-udp` | Connectionless UDP datagram client and server engine | `crax-socket` |
| `crax-dns` | Real RFC 1035 UDP DNS client (A, AAAA, MX, CNAME queries) | `crax-udp` |
| `crax-http` | HTTP/1.1 client, status code parser, header & body decoder | `crax-tcp` |
| `crax-crypto`| SHA-256, SHA3, HMAC-SHA256, constant-time compare, CSPRNG | None (Core Crypto) |
| `crax-cert` | X.509 certificate subject inspection and SHA-256 fingerprinting | `crax-crypto` |
| `crax-tls` | TLS 1.3 connection management with OpenSSL native engine | `crax-tcp`, `crax-cert` |
| `crax-https` | TLS 1.3 encrypted HTTPS GET/POST/custom client | `crax-tls`, `crax-http` |
| `crax-websocket`| RFC 6455 WebSocket client with bitwise frame masking | `crax-tcp`, `crax-crypto` |
| `crax-proxy` | HTTP CONNECT and RFC 1928 SOCKS5 tunnel negotiation | `crax-tcp` |
| `crax-packet`| Raw IPv4, TCP, UDP header parsing and RFC 1071 checksums | `crax-net` |
| `crax-netdiag`| Real-time TCP RTT latency probe, port scanner, ifaddrs | `crax-socket`, `crax-net` |
| `crax-auth` | Timing-attack resistant API signatures and Bearer token auth | `crax-crypto` |

---

## 3. Platform Abstraction Layer (PAL) Isolation

To maintain strict pure-CRAX public APIs while leveraging native Linux kernel system calls and hardware acceleration, the CRAX Native Compiler injects an isolated **Platform Abstraction Layer (PAL)** during native code generation.

1. **System Call Encapsulation**: POSIX socket APIs (`socket`, `bind`, `listen`, `accept`, `connect`, `send`, `recv`, `sendto`, `recvfrom`, `setsockopt`, `fcntl`, `poll`) are wrapped within `crax_pal_*` static C11 routines.
2. **Deterministic Error Handling**: Error codes (`errno`) are mapped to the typed CRAX `NetworkError` enum (`ERR_SOCKET_CREATE`, `ERR_HOST_UNREACHABLE`, `ERR_CONNECTION_REFUSED`, `ERR_TIMEOUT`, `ERR_TLS_HANDSHAKE`).
3. **No Hidden Runtime State**: The PAL operates with thread-local memory buffers (`__thread`) and Zero Runtime overhead, enabling static linking directly into native ELF binaries.

---

## 4. Memory Safety & Concurrency Model

- **Compile-Time Borrow Checker**: Enforces exclusive mutable access or multiple immutable borrows, preventing data races and iterator invalidations at compile time.
- **Dead-Store Resistant Memory Wiping**: Secrets such as HMAC keys, private session tokens, and TLS master secrets are sanitized with `crax_secure_wipe()` (volatile pointer casting) to defeat compiler dead-code elimination.
- **Lock-Free Concurrency**: Atomic variables (`be int counter`) compile to C11 `_Atomic` operations, while multi-threaded network workers utilize reader-writer locks (`readlock`, `writelock`) and CSP channels (`channel`) for thread communication.
