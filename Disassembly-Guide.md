# Disassembly Guide 🔍

Understanding the disassembly output of `dex-parser-rust`.

## Logic Flow Labels
We use **Physical Address Labeling** to make control flow graph (CFG) analysis easier. 
- Branch instructions like `goto` or `if-*` point to an absolute label.
- Labels are printed right above the target instruction.

**Example:**
```text
      :label_001e
0x001e: if-ge v3, v1, :label_004a
...
0x0048: goto :label_001e
```

## Integrated Debug Info
If the DEX file contains a `debug_info_item`, the engine will interleave this information directly into the disassembly using Smali-style directives:

- `.line <num>`: Indicates the original Java source line number.
- `.local "<name>":<type>`: Indicates the start of a local variable scope in a register.
- `.end local`: Indicates the end of a variable's scope.

## Access Flags
Flags are displayed in a standardized, sorted pipe format:
`PUBLIC | STATIC | FINAL`

## Method Signatures
Methods are resolved into their full Dalvik signatures:
`Landroid/content/Context;->getString(I)Ljava/lang/String;`
