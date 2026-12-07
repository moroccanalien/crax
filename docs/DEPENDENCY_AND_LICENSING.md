# CRAX Dependency & Licensing Report

**CRAX Systems Programming Language & High-Performance Networking Stack**  
*Motto: Control, Lightness, Security*

---

## 1. Licensing Model: Proprietary

- **License Type**: Proprietary / Commercial All Rights Reserved.
- **Copyright**: (C) CRAX Systems. All rights reserved.
- **Terms**: This software, the CRAX Native Compiler, and all standard library modules (`crax-*`) are proprietary technology. No open-source license (such as GPL, MIT, Apache 2.0, or BSD) applies to the CRAX core codebase.

---

## 2. Dependency Architecture & Zero Runtime Philosophy

CRAX embraces a strict **Zero Runtime Philosophy**:
1. **No Language Virtual Machine (VM)**: No JVM, CLR, or BEAM bytecode VM.
2. **No Garbage Collector (GC)**: Deterministic, stack-allocated, or manually managed memory using compile-time borrow semantics.
3. **Static Linking Default**: CRAX binaries link statically against standard runtime shims, creating standalone native ELF binaries.
4. **Minimal External Shared Library Linking**:
   - `libssl.so` (OpenSSL TLS 1.3 Engine)
   - `libcrypto.so` (OpenSSL Cryptographic Engine & CSPRNG)
   - `libpthread.so` (POSIX Threads & Lock Primitives)
   - `libc.so` (Standard C Library)
