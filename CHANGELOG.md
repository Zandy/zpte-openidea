# Changelog

## 0.1.2 — 2026-12-17

- 新建模板骨架与文件模板默认后缀改为 `.zpte.htm`（`templates/basic.zpte.htm`），
  README 同步文件名并补充后缀推荐说明；`.zpte` 与 `.zpte.htm` 识别保持不变
- README 对齐 zpte-language-server 0.7.1 的客户端感知语义图例：OpenIDEA 会话
  使用 4 类兼容图例（`property` / `function` / `parameter` / `constant`），
  指令定界符/名称/闭合、is 测试、连接词、as/with 与数字映射为
  `function` + `declaration` 修饰符取蓝色 `#56a8f5`（贴近 PhpStorm 关键字
  青蓝色），覆盖变量/字符串/过滤器/属性名与转义展示行

## 0.1.1 — 2026-12-16

- 文档对齐当前 zpte-language-server 能力：补充 `formatting` / `codeAction`
  说明，记录引擎 v1.22.0 基线及 `ZPTE_ENGINE_PATH` / `enginePath` 引擎定位配置
  （含 server 根目录内的次级回退）。
- `process:zpte-lsp` 能力声明改为 `optional`（可选增强）：不授予时仍保留
  `.zpte` / `.zpte.htm` 识别、HTML 基础高亮与模板骨架，授予后启用 LSP 能力。

## 0.1.0

- 首个版本：`.zpte` / `.zpte.htm` 文件识别、HTML 基础高亮、基础模板、
  zpte-language-server LSP 接线（诊断/补全/悬停/跳转/大纲/折叠/语义着色）。
