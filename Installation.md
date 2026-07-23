# Installation Guide 🛠️

`dex-parser-rust` requires the Rust toolchain to be installed on your system.

## Prerequisites

- **Rust**: Version 1.70 or higher is recommended.
  - Install via [rustup.rs](https://rustup.rs/):
    ```bash
    curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh
    ```
    
## Building from Source

1. Clone the repository:
   ```bash
   git clone https://github.com/damarkuncoro/dex-parser-rust.git
   cd dex-parser-rust
   ```
   
2. Build the release version:
   ```bash
   cargo build --release
   ```
   
The compiled binary will be located at `./target/release/dex-parser-rust`.

## Verifying the Installation

Run the following command to check the version and ensure everything is working:
```bash
./target/release/dex-parser-rust --version
```
