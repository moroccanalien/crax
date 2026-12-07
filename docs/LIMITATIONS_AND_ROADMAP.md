# CRAX Networking Limitations & Future Roadmap

**CRAX Systems Programming Language**  
*Motto: Control, Lightness, Security*

---

## 1. Current State & Remaining Limitations

1. **Protocol Breadth**:
   - HTTP/1.1 is fully supported. HTTP/2 multiplexing and HTTP/3 (QUIC / UDP) are currently under development for v1.1.
   - SOCKS5 implementation supports `NO_AUTHENTICATION_REQUIRED` (Method `0x00`). Username/Password authentication (Method `0x02`) is slated for v1.1.
2. **Asynchronous I/O Engine**:
   - Current I/O model utilizes POSIX non-blocking sockets with `poll()` / `select()` and thread-pool concurrency. High-performance Linux `io_uring` and `epoll` event-loop runtimes are slated for the next major milestone.
3. **Platform Scope**:
   - First-class native support is currently optimized for `x86_64-linux-gnu`. ARM64 (`aarch64`) and RISC-V (`riscv64`) cross-compilation targets are in preview.

---

## 2. Engineering Roadmap

- **v1.1.0 (Q1 2027)**:
  - High-performance `crax-uring` backend with zero-copy network buffers.
  - SOCKS5 RFC 1929 username/password proxy authentication.
  - Native DNS-over-HTTPS (DoH) and DNS-over-TLS (DoT) resolver engines.
- **v1.2.0 (Q2 2027)**:
  - QUIC and HTTP/3 transport library (`crax-quic`, `crax-http3`).
  - Native raw packet sniffing with eBPF / XDP hardware bypass.
  - ARM64 native target support with cryptographic NEON acceleration.
