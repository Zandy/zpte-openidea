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
| Directive/variable/keyword coloring | zpte-lsp `semanticTokens` | server 0.7.1 detects `clientInfo.name = OpenIDEA` and serves a 4-type compatibility legend (`property` / `function` / `parameter` / `constant`) that fits this IDE's `TYPE_CLASS` table (which does not map `string`/`keyword`/`number`/`comment` and would drop them): directive delimiters/names/closing, `is not empty` tests, logical connectives, `as`/`with` and numbers → `function` + `declaration` modifier (`.cm-sem-function.cm-sem-declaration` renders with `--syn-function` blue `#56a8f5`, close to PhpStorm's cyan/blue keywords); variables and output expressions → `property`; filter names → `function` (function-call foreground); attribute names → `parameter`; quoted strings → `constant`; template comments stay HTML-comment gray. Directive arguments, output bodies and escaped display lines (`&lt;!--{if \$x ...}--&gt;`) are tokenized by role |
| Diagnostics | zpte-lsp `publishDiagnostics` | Structural errors ZPTE1xx (ZPTE100–ZPTE107 / ZPTE110), line numbers + suggestions |
| Completion / hover / go-to-definition | zpte-lsp | Directives / filters / is tests / include paths |
| Outline / folding | zpte-lsp | Block directive hierarchy and ranges |
| Formatting | zpte-lsp `formatting` | Conservative block-structure indentation (directive lines only) |
| Code actions | zpte-lsp `codeAction` | Quick fixes: append missing closing tag, remove extra closing tag, insert missing `=` after bare `with` |
| New template | `templates/basic.zpte.htm` | Base skeleton for new `.zpte.htm` files |

Template suffix recommendation: **`.zpte.htm`** is recommended for new templates (previewable directly as HTML in a browser, with a dedicated file type, and used by the default new-template skeleton); **`.zpte`** is also supported for pure IDE projects; plain `.htm` is kept for compatibility and is not taken over by this plugin.

## Installation

### 1. Install zpte-language-server

Requires PHP 5.6+ and a ZPTE engine checkout at the v1.22.0 baseline (diagnostics reuse the
engine's `validateDetailed()`; v1.21.0+ uses the `Zpte` entry point, older engines fall back to
`Zandy_Template`). Put the server's `bin/zpte-lsp` on your `PATH`:

```bash
git clone https://github.com/Zandy/zpte-language-server.git
ln -s "$PWD/zpte-language-server/bin/zpte-lsp" /usr/local/bin/zpte-lsp
zpte-lsp --version 2>/dev/null || true
```

Alternatively, in OpenIDEA's **Settings › Languages & Frameworks › Language Servers**, point the
executable/arguments of `zpte-lsp` to an absolute path.

The server locates the engine `Template.php` in this order:

1. `initializationOptions.zpte.enginePath` (explicit LSP initialization option);
2. environment variable `ZPTE_ENGINE_PATH`;
3. sibling layout `../php-template-engine/Template.php`;
4. secondary fallback inside the server root: `php-template-engine/Template.php`.

For this plugin, set `ZPTE_ENGINE_PATH` in the environment that launches OpenIDEA, or pass
`initializationOptions.zpte.enginePath` from a client/launcher that supports initialization
options:

```bash
export ZPTE_ENGINE_PATH=/path/to/php-template-engine/Template.php
```

If no engine is found, structural diagnostics are disabled (logged on STDERR) and the remaining
LSP features keep working.

### 2. Install this plugin

```bash
# In the plugin directory
openidea-plugin check
openidea-plugin pack          # generates zandy.zpte-<version>.oiplugin
```

In OpenIDEA: **Settings › Plugins › ⚙ › Install Plugin from Package File…**, pick the generated
`.oiplugin`, and approve the optional `process:zpte-lsp` capability when prompted. Denying it keeps
HTML base highlighting and templates working, but disables LSP features.

For development and debugging you can use `openidea-plugin link` directly, then Reload under
**Settings › Plugins › Linked for development**.

## Verification

Validated with the official `openidea-plugin 0.1.57` (plugin API 1.20):

```text
openidea-plugin check  → ok (capability process:zpte-lsp declared optional)
```

A data-driven plugin (`code: none`) loads no WASM; its only capability is the optional
`process:zpte-lsp`. Local `dist/` packages are not committed or redistributed; run
`openidea-plugin pack` locally when you need a package.

## Notes and Limitations

- OpenIDEA's tree-sitter grammars are a built-in whitelist; plugins cannot register new tree-sitter
  grammars directly. This plugin falls back to HTML base mode + LSP semantic coloring.
- In HTML mode `<!--{...}-->` is first colored as a comment; zpte-lsp's semanticTokens override
  the directive delimiters/name/keywords/variables/strings in both directive tags and output
  expressions (including escaped display lines such as `&lt;!--{if \$x ...}--&gt;`). If you don't
  see directive colors, make sure the language server has started and semantic tokens are not
  disabled.
- `formatting` only re-indents block directive lines by nesting depth; non-directive lines,
  literal/php/protected zones are left untouched. `codeAction` provides quick fixes for unclosed or
  extra closing block tags and bare `with` attributes; it is not a general-purpose refactoring
  engine.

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
| 指令/变量/关键字着色 | zpte-lsp `semanticTokens` | server 0.7.1 检测 `clientInfo.name = OpenIDEA` 后下发 4 类兼容图例（`property` / `function` / `parameter` / `constant`），适配本 IDE `TYPE_CLASS` 映射表（未收录 `string`/`keyword`/`number`/`comment`，会被静默丢弃）：指令定界符/指令名/闭合、`is not empty` 测试、逻辑连接词、`as`/`with` 与数字 → `function` + `declaration` 修饰符（`.cm-sem-function.cm-sem-declaration` 取 `--syn-function` 蓝色 `#56a8f5`，贴近 PhpStorm 关键字青蓝色）；变量与输出表达式 → `property`；过滤器名 → `function`（走 function-call 前景色）；属性名 → `parameter`；引号字符串 → `constant`；模板注释保持 HTML 注释灰。指令参数、输出体与转义展示行（`&lt;!--{if \$x ...}--&gt;`）均按角色分词 |
| 诊断 | zpte-lsp `publishDiagnostics` | 结构错误 ZPTE1xx（ZPTE100–ZPTE107 / ZPTE110），行号 + 建议 |
| 补全 / 悬停 / 跳转 | zpte-lsp | 指令 / 过滤器 / is 类型 / include 路径 |
| 大纲 / 折叠 | zpte-lsp | 块指令层级与区间 |
| 格式化 | zpte-lsp `formatting` | 保守的块结构缩进（仅指令行） |
| 代码操作 | zpte-lsp `codeAction` | 快速修复：补缺失闭合标签、删除多余闭合标签、给裸 `with` 补 `=` |
| 新建模板 | `templates/basic.zpte.htm` | 新建 `.zpte.htm` 文件的基础骨架 |

模板后缀推荐：新增模板推荐 **`.zpte.htm`**（浏览器可直接以 HTML 预览 + 专属文件类型，新建模板骨架已默认采用）；纯 IDE 项目也可用 **`.zpte`**；普通 `.htm` 保留向后兼容，插件不主动接管。

## 安装

### 1. 安装 zpte-language-server

需要 PHP 5.6+，以及 v1.22.0 基线的 ZPTE 引擎检出（诊断复用引擎的
`validateDetailed()`；v1.21.0+ 走 `Zpte` 入口，更老版本回退
`Zandy_Template`）。把 server 的 `bin/zpte-lsp` 放到 `PATH`：

```bash
git clone https://github.com/Zandy/zpte-language-server.git
ln -s "$PWD/zpte-language-server/bin/zpte-lsp" /usr/local/bin/zpte-lsp
zpte-lsp --version 2>/dev/null || true
```

也可以在 OpenIDEA 的 **Settings › Languages & Frameworks › Language Servers**
里把 `zpte-lsp` 的 executable/arguments 指到绝对路径。

server 按以下顺序定位引擎 `Template.php`：

1. `initializationOptions.zpte.enginePath`（LSP 初始化选项显式指定）；
2. 环境变量 `ZPTE_ENGINE_PATH`；
3. 同级目录 `../php-template-engine/Template.php`；
4. server 根目录内的次级回退：`php-template-engine/Template.php`。

本插件可在启动 OpenIDEA 的环境里设置 `ZPTE_ENGINE_PATH`，或在支持初始化选项的
客户端/启动配置中传入 `initializationOptions.zpte.enginePath`：

```bash
export ZPTE_ENGINE_PATH=/path/to/php-template-engine/Template.php
```

找不到引擎时结构诊断停用（STDERR 记录日志），其余 LSP 能力不受影响。

### 2. 安装本插件

```bash
# 在插件目录
openidea-plugin check
openidea-plugin pack          # 生成 zandy.zpte-<version>.oiplugin
```

OpenIDEA：**Settings › Plugins › ⚙ › Install Plugin from Package File…**
选择生成的 `.oiplugin`，提示时允许可选的 `process:zpte-lsp` 能力；拒绝后仍保留
HTML 基础高亮与模板骨架，但 LSP 能力不可用。

开发调试可直接 `openidea-plugin link`，在 **Settings › Plugins › Linked for development**
里 Reload。

## 验证

已用官方 `openidea-plugin 0.1.57`（plugin API 1.20）校验：

```text
openidea-plugin check  → ok（process:zpte-lsp 能力声明为 optional）
```

数据型插件（`code: none`），不加载 WASM；唯一能力是可选的 `process:zpte-lsp`。
本地 `dist/` 包不纳入提交也不再分发；需要安装包时本地运行
`openidea-plugin pack` 生成。

## 说明与限制

- OpenIDEA 的 tree-sitter 语法是内置白名单，插件不能直接注册新的 tree-sitter
  语法；本插件用 HTML 基础模式 + LSP 语义着色兜底。
- `<!--{...}-->` 在 HTML 模式下先按注释着色，zpte-lsp 的 semanticTokens 会覆盖
  指令标签与输出表达式（含 `&lt;!--{if \$x ...}--&gt;` 转义展示行）中的定界符/
  指令名/关键字/变量/字符串；若看不到指令色，请确认语言服务已启动、
  semantic tokens 未被关闭。
- `formatting` 仅按块深度重排指令行缩进，非指令行、literal/php/保护区保持不动；
  `codeAction` 提供未闭合/多余闭合块标签与裸 `with` 属性的快速修复，不是通用重构
  引擎。
