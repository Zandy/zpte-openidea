# zpte-openidea — OpenIDEA Language Plugin for ZPTE

The **OpenIDEA** language plugin for [ZPTE](../php-template-engine) (Zandy PHP Template Engine):
`.zpte` / `.zpte.htm` file recognition, basic HTML highlighting, new template scaffolding, plus
diagnostics, completion, hover, go-to-definition, outline, folding and semantic coloring via
[zpte-language-server](../zpte-language-server).

A data-driven plugin (no WASM code): language definition + file template + LSP wiring, all declared
in the OpenIDEA official language definition format.

## Features

| Capability | Source | Notes |
|---|---|---|
| File recognition | `languages/zpte.toml` | `.zpte` / `.zpte.htm` (compound extension) |
| Basic highlighting | `ui-mode = "HTML"` | Instant coloring of HTML tags/attributes/strings |
| Directive/variable/keyword coloring | zpte-lsp `semanticTokens` | `directive / output / filter / string / keyword` overlays |
| Diagnostics | zpte-lsp `publishDiagnostics` | Structural errors ZTE101–107, line numbers + suggestions |
| Completion / hover / go-to-definition | zpte-lsp | Directives / filters / is tests / include paths |
| Outline / folding | zpte-lsp | Block directive hierarchy and ranges |
| New template | `templates/basic.zpte` | Base skeleton for new `.zpte` files |

## Installation

### 1. Install zpte-language-server

Requires PHP 5.6+. Put the server's `bin/zpte-lsp` on your `PATH`:

```bash
git clone https://github.com/Zandy/zpte-language-server.git
ln -s "$PWD/zpte-language-server/bin/zpte-lsp" /usr/local/bin/zpte-lsp
zpte-lsp --version 2>/dev/null || true
```

Alternatively, in OpenIDEA's **Settings › Languages & Frameworks › Language Servers**, point the
executable/arguments of `zpte-lsp` to an absolute path.

### 2. Install this plugin

```bash
# In the plugin directory
openidea-plugin check
openidea-plugin pack          # generates zandy.zpte-0.1.0.oiplugin
```

In OpenIDEA: **Settings › Plugins › ⚙ › Install Plugin from Package File…**, pick the generated
`.oiplugin`, and allow the `process:zpte-lsp` capability when installing.

For development and debugging you can use `openidea-plugin link` directly, then Reload under
**Settings › Plugins › Linked for development**.

## Verification

Validated with the official `openidea-plugin 0.1.57` (plugin API 1.20):

```text
openidea-plugin check  → ok
openidea-plugin pack   → zandy.zpte-0.1.0.oiplugin (3.4 KiB, unsigned)
```

A data-driven plugin (`code: none`) loads no WASM; the only capability is `process:zpte-lsp`.

## Notes and Limitations

- OpenIDEA's tree-sitter grammars are a built-in whitelist; plugins cannot register new tree-sitter
  grammars directly. This plugin falls back to HTML base mode + LSP semantic coloring.
- In HTML mode `<!--{...}-->` is first colored as a comment; zpte-lsp's semanticTokens override the
  directive/variable/keyword parts. If you don't see directive colors, make sure the language server
  has started and semantic tokens are not disabled.
- zpte-language-server does not yet implement `formatting` / `codeAction`, so the plugin does not
  offer formatting or quick fixes for now; once the server ships those capabilities they can be
  enabled directly in the language definition's `features`.
