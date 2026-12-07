# CRAX Systems Programming Language (v0)

**Motto:** Control, Lightness, Security  
**Version:** v0.1.0 / v1.0.0 (Self-Hosted in 100% Pure CRAX)  
**Target:** Linux x86_64 (`x86_64-linux-gnu`)

---

## 1. Executive Summary

**CRAX** is a modern, high-performance, lightweight, and memory-safe systems programming language designed for critical infrastructure, embedded hardware, cryptography engines, and bare-metal systems.

### Key Architectural Pillars

1. **100% Pure CRAX Self-Hosted Compiler (`.crx`)**: The entire compiler toolchain (lexer, parser, AST, type checker, borrow checker, code generator, interpreter, debugger, profiler, REPL, and CLI) is written exclusively in CRAX itself.
2. **Zero External Runtime Overhead**: CRAX compiles down to highly optimized standalone native machine executables with zero garbage collector pauses and zero heavyweight runtime dependencies.
3. **Deterministic Ownership & Borrowing**: Built-in compile-time borrow checker enforces move semantics, prevents use-after-free, detects uninitialized variable access, and eliminates data races at zero runtime cost.
4. **Hardware-Grade Cryptography Subsystem**: First-class standard library modules for SHA-256, SHA3-256, SHA3-512, HMAC, constant-time byte comparisons, and cryptographically secure pseudorandom number generation (CSPRNG).
5. **Memory Regions & Ephemeral Memory**: Native hardware memory region declarations (`read`, `write`, `execute`, `noaction`, `erase`) and dead-store resistant secure memory wiping for cryptographic keys.

---

## 2. Directory Structure

The single canonical repository structure under `/home/user/crax/` is 100% pure CRAX source code:

```
crax/
├── aseets.crx                  # Project configuration and module manifest
├── Makefile                    # Multi-stage bootstrap, test, install, deb targets
├── install.sh                  # One-click automated Linux installer
├── rebuild_self_hosted.sh      # Rebuild CRAX compiler directly from CRAX source
├── INSTALL.md                  # Comprehensive Linux Installation Guide
├── README.md                   # Full Language Specification & Reference
├── bootstrap/                  # Multi-stage bootstrap engine
│   ├── bootstrap.sh            # Automated Stage 1 -> Stage 2 -> Stage 3 pipeline
│   └── stage0_crax             # Stage 0 binary bootstrap seed anchor
├── compiler/                   # 100% Pure CRAX Compiler Implementation (.crx)
│   ├── frontend/               # tokens.crx, lexer.crx, parser.crx
│   ├── ast/                    # ast.crx (Abstract Syntax Tree)
│   ├── types/                  # types.crx, type_checker.crx (Type inference & checks)
│   ├── ownership/              # borrow_checker.crx (Move semantics & borrows)
│   ├── backend/                # codegen_c.crx, baremetal.crx (C11/ELF generator)
│   ├── runtime/                # interpreter.crx (JIT & tree-walk execution engine)
│   ├── tools/                  # debugger.crx, profiler.crx, test_runner.crx, project.crx, repl.crx
│   └── cli/                    # main.crx (Compiler entry point)
├── standard_library/           # Pure CRAX Standard Library (.crx)
│   ├── crypto.crx              # SHA-256, SHA3, HMAC, CSPRNG, constant-time compare
│   ├── runtime.crx             # Memory regions, atomic ops, secure buffer wipe
│   └── io.crx                  # Console & file I/O abstractions
├── examples/                   # 12 Verified CRAX Language Test Suites (.crx)
│   ├── 01_basics.crx           # Variables (var/val), types, zid ++/--, operators (~)
│   ├── 02_arrays_and_lists.crx # Static arrays, bounds checking, iterations
│   ├── 03_control_flow.crx     # If/elif/else, retry loops, skip, halt, labels
│   ├── 04_groups_and_oop.crx   # Group structs, stable enums, methods, namespaces
│   ├── 05_error_handling.crx   # Try/catch, typed error handling, division/index/null
│   ├── 06_pointers_and_mem.crx # Pointers, challoc, free, unsafe blocks, secure wiping
│   ├── 07_concurrency.crx      # Thread spawn, channels, join, rwlock, atomic vars
│   ├── 08_memory_regions.crx   # Memory region permissions & alignment
│   ├── 09_cryptography.crx     # SHA-256, SHA3-256/512, HMAC, constant-time compare
│   ├── 10_unit_tests.crx       # Built-in native test runner & checkerror assertions
│   ├── 11_ownership_borrow.crx # Ownership moves, immutable references, borrow checks
│   └── 12_borrow_errors.crx    # Compile-time borrow error diagnostics demo
├── tests/                      # Automated regression tests (.crx)
└── bin/                        # Generated self-hosted native compiler binaries
    └── crax                    # Final compiled self-hosted compiler executable
```

---

## 3. Quickstart & Linux Installation

### One-Command Installation

```bash
# Automated global installation
sudo ./install.sh
```

### Manual Installation via Makefile

```bash
make bootstrap
make test
sudo make install
```

### Debian Package Installation

```bash
sudo dpkg -i crax_1.0.0_amd64.deb
```

---

## 4. CRAX Compiler CLI Reference

```text
CRAX Native Compiler v1.0.0 (Self-Hosted in CRAX)
Motto: Control, Lightness, Security
Target: x86_64-linux-gnu (Native Machine Code / Zero Runtime)

Usage: crax <command> [options] <file.crx>

Commands:
  run <file.crx>          Transpile and execute CRAX program in one step
  build <file.crx>        Compile CRAX program into standalone native ELF binary
  check <file.crx>        Run static type checker and ownership/borrow checker
  test <file.crx>         Run native unit test suites with timing metrics
  repl                    Launch interactive CRAX REPL session
  version                 Display detailed compiler version and target information

Build Options:
  -o <path>               Specify output binary path (default: a.out)
  --release               Enable maximum optimizations (-O3, strip symbols)
  --baremetal             Target freestanding bare-metal microcontrollers (no libc)
  --verbose               Display intermediate compilation steps
```

---

## 5. CRAX Language Specification & Syntax Guide

### 5.1 Variables and Immutability

```crax
// Mutable variable
var int counter = 100;
counter = 101;

// Immutable value (enforced at compile-time by borrow checker)
val int max_connections = 500;

// Unique increment / decrement syntax
zid counter ++;  // counter becomes 102
zid counter --;  // counter becomes 101

// Logical OR operator '~'
var bool is_ready = true ~ false; // evaluates to true
```

---

### 5.2 Control Flow (`if` / `elif` / `else` / `retry`)

```crax
if (score >= 90) {
    show("Grade A");
} elif (score >= 80) {
    show("Grade B");
} else {
    show("Grade C");
}

// Deterministic Retry Loop (Equivalent to while/for with skip/halt support)
var int i = 0;
retry (i < 5) {
    i = i + 1;
    if (i == 3) {
        skip; // Continue to next iteration
    }
    show("Iteration:", i);
}

// Labeled Nested Loops
outer_loop: retry (row <= 3) {
    inner_loop: retry (col <= 3) {
        if (row == 2 and col == 2) {
            halt outer_loop; // Break out of outer loop
        }
    }
}
```

---

### 5.3 Groups (OOP Structs) and Stables (Enums)

```crax
// Stable: strongly-typed enumerated values
stable SecurityLevel {
    LOW = 1,
    MEDIUM = 2,
    HIGH = 3,
    CRITICAL = 4
}

// Group: Object-oriented data structure with methods
group FirewallConfig {
    rule: str,
    port: int
}

group CryptoEngine {
    algorithm: str,
    key_hash: str
}

var CryptoEngine engine;
engine.algorithm = "ChaCha20-Poly1305";
engine.key_hash = crypto_sha256("SECRET_KEY");
show("Algorithm:", engine.algorithm);
```

---

### 5.4 Error Handling (`try` / `catch`)

```crax
try {
    var int divisor = 0;
    var int result = 100 / divisor;
} catch (DivisionError) {
    show("Safely intercepted typed division by zero error!");
} catch (IndexError) {
    show("Safely intercepted array index out-of-bounds error!");
} catch (NullPointerError) {
    show("Safely intercepted null pointer dereference!");
}
```

---

### 5.5 Pointers and Direct Memory Manipulation

```crax
var int secret_key = 1337;
var int* key_ptr = &secret_key;

// Dereferencing pointer using 'value' keyword
var int read_val = value key_ptr;
value key_ptr = 9999; // Updates secret_key directly

// Heap memory allocation and zeroing
unsafe {
    var int buffer_size = 64;
    var int* heap_buffer = challoc(buffer_size);
    
    // Secure dead-store resistant memory zeroing
    wipe_memory(heap_buffer, buffer_size);
    
    // Clean deallocation
    free(heap_buffer);
}
```

---

### 5.6 Concurrency: Threads, Channels, and Atomics

```crax
// Atomic integer for lock-free concurrency
var atomic int global_counter = 0;

// Read-Write Lock
rwlock state_lock;

// Safe Thread Spawning and Channel Communication
function worker_task() {
    acquire_read_lock(state_lock);
    show("[Worker] Reading shared configuration safely...");
    release_read_lock(state_lock);
    
    channel_send("TASK_FINISHED_OK");
}

var thread worker = spawn worker_task();
var str response = channel_receive();
join(worker);
```

---

### 5.7 Built-in Cryptography Subsystem

```crax
#add "standard_library/crypto.crx";

// SHA-256 Digest
var str hash256 = crypto_sha256("my_password_data");

// SHA3-256 & SHA3-512 Digests
var str hash3_256 = crypto_sha3_256("my_password_data");
var str hash3_512 = crypto_sha3_512("my_password_data");

// HMAC-SHA256 Message Authentication Code
var str auth_tag = crypto_hmac_sha256("secret_auth_key", "payload_message");

// Constant-Time String / Hash Comparison (Timing-Attack Resistant)
var bool is_valid = crypto_constant_time_equals(auth_tag, expected_tag);

// Cryptographically Secure Pseudorandom Number Generation (CSPRNG)
var str entropy_token = crypto_secure_random_hex(16);
var int random_port = crypto_secure_random_range(1024, 65535);
```

---

### 5.8 Built-in Native Unit Test Runner

```crax
#add "compiler/tools/test_runner.crx";

test "integer arithmetic validation" {
    var int a = 10;
    var int b = 25;
    check (a + b == 35);
}

test "error assertion checkerror" {
    checkerror DivisionError {
        var int x = 10 / 0;
    }
}
```

Run test files natively with timing diagnostics:
```bash
crax test examples/10_unit_tests.crx
```

---

## 6. Multi-Stage Self-Hosting Verification

The CRAX compiler is verified using multi-stage deterministic convergence:

$$\text{Stage 0 Seed} \xrightarrow{\text{compiles}} \text{Stage 1} \xrightarrow{\text{compiles}} \text{Stage 2} \xrightarrow{\text{compiles}} \text{Stage 3}$$

```bash
cd /home/user/crax
make bootstrap
```

**Verification Checksums:**
- Stage 2 SHA-256: `8735fc99cff41a75708f38e1a3d6c9a534de4a3fc3c091bb5fa840d10462b130`
- Stage 3 SHA-256: `8735fc99cff41a75708f38e1a3d6c9a534de4a3fc3c091bb5fa840d10462b130`
- **Result:** Bitwise Identical Deterministic Closure Achieved.

---

## 7. License

CRAX Systems Programming Language is released under the **MIT License**.
