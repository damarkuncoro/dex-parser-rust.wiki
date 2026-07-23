# CLI Usage Guide 💻

The `dex-parser-rust` command-line interface is designed to be intuitive and powerful.

## Basic Syntax
```bash
dex-parser-rust [OPTIONS] <PATH>
```

## Arguments
| Argument | Description |
| :--- | :--- |
| `<PATH>` | Path to the `.dex` or `.apk` file you want to analyze. |

## Options
| Option | Short | Description | Default |
| :--- | :--- | :--- | :--- |
| `--format` | `-f` | Output format: `text` or `json`. | `text` |
| `--verbose` | `-v` | Enable detailed logging during the parsing process. | `false` |
| `--help` | `-h` | Show help information. | - |
| `--version` | `-V` | Show version and Git commit hash. | - |

## Examples

### Parse an APK (Multidex)
```bash
./dex-parser-rust my_app.apk
```

### Export whole DEX structure to JSON
```bash
./dex-parser-rust classes.dex -f json > classes.json
```

### Trace logic using terminal pipes
```bash
./dex-parser-rust classes.dex | grep "invoke-static"
```
