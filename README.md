# Sidra Language Support for VS Code

Official Visual Studio Code extension for the [Sidra](https://github.com/sidra-lang/sidra.sdr) programming language (`.sdr`), powered by the built-in `sidra lsp` Language Server.

## Features

- **Syntax Highlighting**: Canonical TextMate grammar (`syntaxes/sidra.tmLanguage.json`, synced with [`sidra-lang/sidra.tmLanguage`](https://github.com/sidra-lang/sidra.tmLanguage)) covering Sidra keywords (`for`/`break`/`continue`/`cell`), `pub opaque data`, `verified def` contracts (`requires`/`ensures`/`invariant`/`decreases`/`forall`/`exists`/`==>`), C `extern` FFI (`extern data`, `extern init`, `ptr`/`noalloc`), `///`/`//!` doc comments, radix/separator/suffixed numeric literals (`0x`, `0o`, `0b`, `_`, `i32`/`i64`/`f32`), strings/escapes, `..`/`|>`/`<-`/`@`/`?` operators, and built-in types/primitives.
- **Language Configuration**: Auto-closing brackets/quotes, comment toggling (`//` and `/* ... */`), and indentation rules (`language-configuration.json`).
- **Live Diagnostics**: Real-time lex/parse/type/exhaustiveness/`Send` diagnostics from `sidra lsp`.
- **Hover**: Inferred expression/symbol types combined with `///` doc comments.
- **Go to Definition**: Jump to local bindings, top-level definitions, ADT constructors, and cross-file definitions.
- **Find All References**: Scope-aware cross-file references for local variables, functions, types, enum variants, and struct fields.
- **Rename Symbol**: Scope-aware single-file and cross-file rename with `prepareRename` validation.
- **Inlay Hints**: Inferred `let` variable type hints and function call parameter name hints.
- **Code Actions (Quick Fixes)**: Prefix unused local variables with `_`, insert missing `match` arm skeletons, and auto-import undefined symbols.
- **Document Symbols**: Hierarchical outline of `def`, `extern def`, `data` (+ variants), `type`, `concept` (+ methods), and `instance`.
- **Completion**: Current-module symbols, imported symbols, `std.*` / `sys.*` modules & exports, built-in primitives, and keywords.

## Prerequisites

Ensure the `sidra` compiler binary is installed and available on your `PATH` (or configure `sidra.lsp.path` in VS Code settings):

```sh
# From the sidra.sdr repository root:
make runtime bootstrap && make install
```

## Local Installation (Zero Dependencies)

This extension uses a lightweight, zero-dependency stdio JSON-RPC 2.0 client, so no `npm install` is required for local use.

### Option 1: Symlink into VS Code Extensions Directory

```sh
git clone https://github.com/sidra-lang/sidra-vscode.git
ln -s "$(pwd)/sidra-vscode" "$HOME/.vscode/extensions/sidra-lang"
```

Reload VS Code (`Developer: Reload Window`) and open any `.sdr` file.

### Option 2: Package as `.vsix` and Install

```sh
cd sidra-vscode
npm run check
npm run package   # runs: npx --yes @vscode/vsce package --allow-missing-repository
code --install-extension sidra-lang-0.1.0.vsix
```

### Option 3: Extension Development Host

Open this repository in VS Code and press `F5` to launch an Extension Development Host window.

## Settings

| Setting | Default | Description |
| --- | --- | --- |
| `sidra.lsp.path` | `"sidra"` | Path to the `sidra` CLI executable. |
| `sidra.lsp.args` | `["lsp"]` | Arguments passed to start the LSP server. |
| `sidra.lsp.trace` | `"off"` | Trace JSON-RPC traffic (`"off"`, `"messages"`, or `"verbose"`) in the *Sidra Language Server* output channel. |

## Commands

- **Sidra: Restart Language Server** (`sidra.lsp.restart`) — Restart the underlying `sidra lsp` process.
