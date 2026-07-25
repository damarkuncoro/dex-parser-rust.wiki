# Software Architecture Description (SAD) - ISO/IEC/IEEE 42010:2011 Compliant

## 1. Introduction
This document provides a formal architecture description for `dex-parser-rust`, a high-performance, memory-safe, and modular Android DEX/APK parsing engine. It is structured according to the ISO/IEC/IEEE 42010:2011 standard.

---

## 2. The Four Pillars of dex-parser-rust
The entire design of the system is built upon four foundational pillars:

### I. High Performance (SIMD & Parallelism)
Leveraging modern multi-core hardware via **Rayon** and **SIMD-accelerated** memory operations. The engine parallelizes class processing, linking, and disassembly, while using optimized low-level utilities like `memchr` and chunked-Adler32 for maximum throughput.

### II. Safety & Efficiency (Zero-Copy & Tracking)
Utilizing Rust's ownership model for **Zero-Copy parsing**. A built-in **Byte Tracking Engine** monitors the entire binary stream, ensuring every byte is accounted for and identifying hidden/unreferenced "dark data".

### III. Modular SSOT (Single Source of Truth)
A centralized **Intelligence Layer** (`AnalysisReport`) serves as the SSOT for all forensic findings. This modular design isolates parsing logic from security conclusions, allowing for rapid expansion of detection capabilities.

### IV. Forensic Intelligence (Entropy & Scanning)
Providing automated security insights through **Shannon Entropy analysis** (to detect packers) and **Automated Regex Scanning** (to detect URLs, IPs, and API Keys) directly at the byte level.

---

## 3. Architecture Viewpoints

### 3.1 Logical Viewpoint
Functional decomposition using the **Linker Pattern** and **Pre-compiled Modular Opcodes**.

### 3.2 Process Viewpoint
A multi-stage intelligence pipeline: **Extraction -> Validation -> Resolution -> Linking -> Forensic Tracking -> Analysis**.

### 3.3 Implementation Viewpoint
Organization of software modules. Includes **Hybrid Compilation** (Native/WASM), **Parking-Lot Mutexes** for high-concurrency, and a **Modular Constant Registry**.

---

## 4. Architecture Views

### 4.1 Logical View
- **`ValidationRule`**: Rule-based engine for pluggable integrity checks.
- **`ByteTracker`**: Bitset-based usage monitor for the binary stream.
- **`DexLinker`**: Central hub for symbol binding and logical assembly.
- **`AnalysisReport`**: The unified model for forensic and security indicators.
- **`OpcodeRegistry`**: Pre-compiled Dalvik instruction metadata for O(1) lookup.

### 4.2 Process View (Data Pipeline)
1. **Stage 1: Atomic Extraction**: Raw binary data is extracted into `RawModels`.
2. **Stage 2: integrity Validation**: Parallel execution of rules.
3. **Stage 4: Modular Linking**: Symbol binding with automated parameter resolution.
4. **Stage 5: Forensic Tracking**: Mapping binary coverage to identify stealth payloads.
5. **Stage 6: Intelligence Analysis**: Automated entropy calculation and data scanning.

### 4.3 Implementation View (Module Structure)
- **`core/`**: Foundational logic (Constants, Instructions, Models, Linker).
- **`readers/`**: Optimized binary stream management.
- **`parsers/`**: Atomic units orchestrated by a centralized `MapProcessor`.
- **`analysis/`**: Intelligence layer for semantic conclusions (Entropy, Scanner).

### 4.4 Deployment View
- **Multi-Platform Native**: Optimized binaries via GitHub Actions.
- **Web Sandbox**: Zero-install environment with **Tiered Forensic Alerting**.
- **C-ABI Export**: Stable FFI layer for polyglot support.

---

## 5. Architecture Rationale
- **Rust Language**: Chosen for memory safety and zero-cost abstractions.
- **Shannon Entropy**: Implemented as a data-agnostic packer detection method.
- **Modular Constants**: Decoupled to avoid "God Object" anti-patterns.
- **Zero-Copy Byte Regex**: Optimized for performance and memory efficiency.

---

## 6. Consistency and Completeness
- All logical traits are mapped to granular implementation files.
- The architecture ensures 100% opcode coverage and strict error handling.
- Compliant with ISO 42010.
