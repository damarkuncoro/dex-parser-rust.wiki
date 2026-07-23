# Library & API Reference 📚

`dex-parser-rust` is not just a tool; it's a powerful library.

## Using as a Rust Crate

Add this to your `Cargo.toml`:
```toml
[dependencies]
dex-parser-rust = { git = "https://github.com/damarkuncoro/dex-parser-rust.git" }
```

### Ergonomic Entry Point
```rust
use dex_parser_rust::DexParser;

fn main() -> Result<(), Box<dyn std::error::Error>> {
    // Parse directly from a file path
    let dex = DexParser::parse_file("classes.dex")?;

    println!("Magic: {:?}", dex.header.magic);
    
    // Access resolved classes
    for class in &dex.class_defs {
        println!("Class: {}, Index: {}", class.name, class.class_idx);
    }
    Ok(())
}
```

## Cross-Language Support (C-ABI / FFI)

You can call the core engine from Python, C++, or Java by compiling it as a shared library.

### Compile as Shared Library
```bash
cargo build --release
# Generates .so, .dylib, or .dll in target/release/
```

### Python Example (ctypes)
```python
import ctypes

# Load the shared library
lib = ctypes.CDLL("./target/release/libdex_parser_rust.dylib")

# Call FFI function
count = lib.get_class_count(b"classes.dex")
print(f"Total classes: {count}")
```
