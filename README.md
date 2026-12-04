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
| 诊断 | zpte-lsp `publishDiagnostics` | 结构错误 ZTE101–107，行号 + 建议 |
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
