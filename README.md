English | [中文](#zpte-openidea--zpte-的-openidea-语言插件)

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
| Diagnostics | zpte-lsp `publishDiagnostics` | Structural errors ZPTE1xx (ZPTE100–ZPTE107 / ZPTE110), line numbers + suggestions |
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

---

[English](#zpte-openidea--openidea-language-plugin-for-zpte) | 中文

# zpte-openidea — ZPTE 的 OpenIDEA 语言插件

[ZPTE](../php-template-engine)（Zandy PHP Template Engine）的 **OpenIDEA** 语言插件：
`.zpte` / `.zpte.htm` 文件识别、HTML 基础高亮、新建模板，以及通过
[zpte-language-server](../zpte-language-server) 提供诊断、补全、悬停、跳转、
大纲、折叠和语义着色。

数据型插件（无 WASM 代码）：语言定义 + 文件模板 + LSP 接线，全部按 OpenIDEA
官方语言定义格式声明。

## 功能

| 能力 | 来源 | 说明 |
|---|---|---|
| 文件识别 | `languages/zpte.toml` | `.zpte` / `.zpte.htm`（复合扩展名） |
| 基础高亮 | `ui-mode = "HTML"` | HTML 标签/属性/字符串即时着色 |
| 指令/变量/关键字着色 | zpte-lsp `semanticTokens` | `directive / output / filter / string / keyword` 叠加 |
| 诊断 | zpte-lsp `publishDiagnostics` | 结构错误 ZPTE1xx（ZPTE100–ZPTE107 / ZPTE110），行号 + 建议 |
| 补全 / 悬停 / 跳转 | zpte-lsp | 指令 / 过滤器 / is 类型 / include 路径 |
| 大纲 / 折叠 | zpte-lsp | 块指令层级与区间 |
| 新建模板 | `templates/basic.zpte` | 新建 `.zpte` 文件的基础骨架 |

## 安装

### 1. 安装 zpte-language-server

需要 PHP 5.6+。把 server 的 `bin/zpte-lsp` 放到 `PATH`：

```bash
git clone https://github.com/Zandy/zpte-language-server.git
ln -s "$PWD/zpte-language-server/bin/zpte-lsp" /usr/local/bin/zpte-lsp
zpte-lsp --version 2>/dev/null || true
```

也可以在 OpenIDEA 的 **Settings › Languages & Frameworks › Language Servers**
里把 `zpte-lsp` 的 executable/arguments 指到绝对路径。

### 2. 安装本插件

```bash
# 在插件目录
openidea-plugin check
openidea-plugin pack          # 生成 zandy.zpte-0.1.0.oiplugin
```

OpenIDEA：**Settings › Plugins › ⚙ › Install Plugin from Package File…**
选择生成的 `.oiplugin`，安装时允许 `process:zpte-lsp` 能力。

开发调试可直接 `openidea-plugin link`，在 **Settings › Plugins › Linked for development**
里 Reload。

## 验证

已用官方 `openidea-plugin 0.1.57`（plugin API 1.20）校验：

```text
openidea-plugin check  → ok
openidea-plugin pack   → zandy.zpte-0.1.0.oiplugin (3.4 KiB, unsigned)
```

数据型插件（`code: none`），不加载 WASM；能力仅 `process:zpte-lsp`。

## 说明与限制

- OpenIDEA 的 tree-sitter 语法是内置白名单，插件不能直接注册新的 tree-sitter
  语法；本插件用 HTML 基础模式 + LSP 语义着色兜底。
- `<!--{...}-->` 在 HTML 模式下先按注释着色，zpte-lsp 的 semanticTokens 会覆盖
  指令/变量/关键字部分；若看不到指令色，请确认语言服务已启动、semantic tokens
  未被关闭。
- 当前 zpte-language-server 尚未实现 `formatting` / `codeAction`，因此插件暂不
  提供格式化与快速修复；等 server 能力补齐后可直接在语言定义 `features` 中启用。
