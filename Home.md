# Welcome to the dex-parser-rust Wiki! 🚀

Welcome to the official documentation for **dex-parser-rust**, a high-performance, memory-safe, and modular Android DEX/APK parsing engine. This project aims to provide a modern alternative to legacy tools, leveraging the power of Rust's parallelism and zero-copy principles.

## 🧭 Navigation

*   **[Technical Architecture](./Technical-Architecture)**: Deep dive into the ISO-compliant design and the "Three Pillars".
*   **[Installation Guide](./Installation)**: How to set up the environment and build the project from source.
*   **[CLI Usage](./CLI-Usage)**: Comprehensive guide on command-line arguments and output formats.
*   **[Library & API Reference](./API-Reference)**: How to integrate `dex-parser-rust` into your own Rust projects or other languages via FFI.
*   **[Disassembly Guide](./Disassembly-Guide)**: Understanding the output format, labels, and integrated debug info.
*   **[Web Integration Guide](./Web-Integration)**: How to build custom Web Analyzers using WASM.
*   **[Performance Benchmarks](./Benchmarks)**: Empirical speed data vs official tools.
*   **[Output Comparison](./Output-Comparison)**: Why our output is better for auditing.

---

## 🌟 The Core Philosophy

The engine is built on three foundational pillars that ensure it stays relevant for modern security research and development:

1.  **Extreme Performance**: Unlike single-threaded legacy tools, we use **Rayon** for data-parallelism, making class processing nearly linear with your CPU core count.
2.  **Safety First**: Built with **Zero-Copy parsing**. We reference the original binary buffer directly using Rust's lifetime model, eliminating heap allocations for strings and preventing memory-related vulnerabilities.
3.  **Radical Modularity**: Every parser (Header, Strings, Methods, etc.) is an atomic unit. The **Linker Engine** then assembles these raw parts into high-level logical objects.

---

## 🔍 At a Glance

| Feature | Supported |
| :--- | :--- |
| **Multidex APK** | ✅ Native |
| **Dalvik Opcodes** | ✅ 100% (0x00 - 0xFF) |
| **Zero-Copy Strings** | ✅ Yes |
| **Parallel Processing** | ✅ Yes (Rayon) |
| **JSON Export** | ✅ Built-in |
| **C-ABI / FFI** | ✅ Yes |
| **Inline Debug Info** | ✅ `.line` & `.local` |
| **Parsing Speed** | 🚀 **~1.17 ms** |
| **XREF Analysis** | 🚀 **~43.17 µs** |
