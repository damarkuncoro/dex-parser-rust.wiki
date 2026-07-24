# Web Integration & WASM Guide 🌐

Learn how to build your own Web-based DEX Analyzer using the `dex-parser-rust` engine. This guide covers integration with JavaScript frameworks using WebAssembly.

## 🚀 Overview

The library provides native support for **WebAssembly** via `wasm-bindgen`. This allows the high-performance Rust engine to run directly in modern web browsers, enabling secure, client-side APK analysis without server-side uploads.

## 🛠️ Build Requirements

To compile the engine for the web, you need `wasm-pack`:

```bash
curl https://rustwasm.github.io/wasm-pack/installer/init.sh -sSf | sh
```

### Build the Package
Run this command in the project root:
```bash
wasm-pack build --target web --out-dir ./pkg
```
This generates a `./pkg` folder containing the compiled `.wasm` binary and JavaScript glue code.

## 🧵 Recommended Architecture: Web Workers

Parsing large APKs (100MB+) can block the browser's main thread. It is **strongly recommended** to run the engine inside a Web Worker to keep your UI smooth and responsive.

### Example: `worker.js`
```javascript
import init, { load_apk_wasm, get_class_details_wasm } from './pkg/dex_parser_rust.js';

onmessage = async (e) => {
    const { type, payload } = e.data;
    await init(); // Initialize the WASM module

    if (type === 'LOAD_APK') {
        // Load APK into Rust memory and return class list
        const metadata = load_apk_wasm(payload);
        postMessage({ type: 'LOAD_SUCCESS', payload: metadata });
    } else if (type === 'GET_CLASS') {
        // Fetch specific class details on demand (Lazy Loading)
        const details = get_class_details_wasm(payload.dexIdx, payload.classIdx);
        postMessage({ type: 'DETAILS_SUCCESS', payload: details });
    }
};
```

## 🧠 Stateful Memory Management

`dex-parser-rust` uses a **Stateful Session** model in WASM.
- **Why?** Sending massive JSON objects across the JS-WASM bridge is slow.
- **How it works**: The engine stores the parsed DEX data in Rust's global memory. JavaScript only holds a lightweight list of class names. Full class details are fetched "on-demand" only when a user selects a class.

## 🔌 API Reference (WASM)

| Function | Input | Output | Description |
| :--- | :--- | :--- | :--- |
| `load_apk_wasm` | `Uint8Array` | `Array<Array<String>>` | Parses APK/DEX and returns class names per DEX file. |
| `get_class_details_wasm` | `dex_idx`, `class_idx` | `Object` | Returns detailed class info and disassembly. |
| `get_wasm_version` | - | `String` | Returns the engine version. |

## 🏗️ Vite Integration

If you are using **Vite**, you will need the `vite-plugin-wasm` and `vite-plugin-top-level-await` plugins.

**`vite.config.js`**:
```javascript
import { defineConfig } from 'vite';
import wasm from 'vite-plugin-wasm';
import topLevelAwait from 'vite-plugin-top-level-await';

export default defineConfig({
  plugins: [
    wasm(),
    topLevelAwait()
  ]
});
```

---

## 💡 Best Practices

1. **Security**: Remind your users that analysis is 100% local. No data leaves their browser.
2. **Error Handling**: Always use `try-catch`. The engine will throw descriptive errors if a DEX file is malformed.
3. **Resiliency**: The engine handles Android's **Modified UTF-8** automatically, ensuring stable string display even for obfuscated apps.
