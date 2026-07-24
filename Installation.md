# Installation Guide 🛠️

There are two ways to get `dex-parser-rust`: using pre-built binaries or building from source.

## 🚀 Option 1: Using Pre-built Binaries (Quickest)

If you don't want to install Rust, you can download the compiled binaries directly:
1. Go to the [Releases](https://github.com/damarkuncoro/dex-parser-rust/releases) page.
2. Download the archive for your operating system (Linux, macOS, or Windows).
3. Extract the archive and run the `dex-parser-rust` executable.

---

## 🛠️ Option 2: Building from Source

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
