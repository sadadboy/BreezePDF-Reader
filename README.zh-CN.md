# BreezePDF Reader

[한국어](README.md) | [English](README.en.md) | [日本語](README.ja.md) | [简体中文](README.zh-CN.md)

**约 6MB，在开发者电脑上 0.1 秒级打开的超轻量 Windows PDF 阅读器**

![BreezePDF Reader 界面 — 极简白主题（Pro 主题）](screenshots/screenshot-zh-CN.png)

BreezePDF Reader 是一款专注于阅读的 Windows 原生 PDF 阅读器。体积仅约 6MB，首页打开很快，界面干净利落，用来替代臃肿、缓慢的 PDF 软件。没有广告，无需账户登录，也不需要网络连接。

> 本仓库仅用于**发布分发**。这里只发布可执行文件和版本说明，不公开源代码。

## 下载与运行

### Microsoft Store（推荐）

- [在 Microsoft Store 获取 BreezePDF Reader](https://apps.microsoft.com/detail/9P5SMP3GXJ5D) — 安装免费，并通过商店自动更新。批注、OCR 等付费 Pro 扩展包可在商店按需一次性购买。

### 免费便携版（无需安装）

1. 从 [v1.1.0 Release](https://github.com/sadadboy/BreezePDF-Reader/releases/tag/v1.1.0) 下载 `BreezePDF-Reader-Free-v1.1.0-win-x64.zip`。
2. 解压后运行其中的 `lightpdf.exe`。**无需安装。**
3. 把 PDF 拖到窗口里，或按 `Ctrl+O` 打开。也可以在资源管理器中右键点击 PDF，选择用本程序打开。

<!-- GIVEAWAY_CODES (placeholder): 新兑换码发放并核实后，在此处加入带编号的兑换码列表。绝不要放入未经核实的代码。 -->

### 运行环境

- Windows 10（1809 或更高版本）或 Windows 11，64 位（x64）
- 无需另外安装运行库（不需要 VC++ 运行库）
- 完全离线运行

### 说明

- 便携版可执行文件没有代码签名，首次运行时 Windows SmartScreen 可能会给出提示。此时请选择**更多信息** → **仍要运行**。（Microsoft Store 版本不会出现此提示。）
- 便携版会把设置和最近文档记录保存在 `lightpdf.exe` 旁边。删除时直接删掉整个文件夹即可。
- 如需设为默认 PDF 程序，请点击程序首页上的**设为默认 PDF 应用**按钮。

## 主要功能

- **超轻量 · 高速**：约 6MB，开发者电脑上首页在 0.1 秒级打开，滚动流畅
- **多标签页**：最多同时打开 16 个文档；上次的标签页、页码和缩放会在下次启动时恢复
- **阅读工具**：文本搜索（`Ctrl+F`）、打印（`Ctrl+P`）、缩放、跳转页面（`Ctrl+G`）、大纲 · 缩略图 · 搜索结果侧栏
- **视图模式**：单页 / 双页 / 书籍模式，适合页面 / 适合宽度，全屏（`F11`），演示（`F5`）
- **舒适阅读**：夜间阅读、深色模式、页面颜色反转
- **快捷翻译**：右键点击选中的文字，在 Google 翻译中打开
- **4 种界面语言**：简体中文、英语、韩语、日语
- **无广告 · 无需登录 · 100% 离线**：不索取账户或支付信息，没有遥测，也不会上传文件。文档只在本机打开。（只有选择网页翻译时，才会在默认浏览器中打开翻译页面。）
- **打开加密 PDF**、拖放打开（可一次拖入多个文件）、最近文档列表

## Pro 扩展包（可选 · 一次性购买）

仅免费版就具备阅读 PDF 所需的全部功能。在 Microsoft Store 中可按需一次性购买（非订阅）Pro 扩展包。

| 扩展包 | 包含的功能 |
| --- | --- |
| 批注与页面编辑 | 高亮、下划线、便签、自由画笔、图片印章，页面旋转 · 排序 · 合并 · 拆分，导出为 PNG/JPG 图片 |
| 离线 OCR 与安全 | 扫描版 PDF 文字识别（Windows 内置 OCR）、永久涂黑敏感信息、水印、移除所有者密码 |
| 全能套装（Total） | 解锁全部 Pro 功能 + 3 款额外主题（极简白 · 深色 Pro · 暖纸张） |

## 常用快捷键

| 按键 | 功能 |
| --- | --- |
| `Ctrl+O` | 打开 |
| `Ctrl+F` | 在文档中查找（`F3` / `Shift+F3`：下一个 / 上一个） |
| `Ctrl+P` | 打印 |
| `Ctrl+G` | 跳转页面 |
| `Ctrl+=` / `Ctrl+-` / `Ctrl+0` | 放大 / 缩小 / 100% |
| `Ctrl+1` / `Ctrl+2` | 适合页面 / 适合宽度 |
| `F9` | 侧栏（大纲 · 缩略图 · 搜索结果） |
| `Ctrl+Shift+N` | 夜间阅读 |
| `Ctrl+Shift+D` | 页面颜色反转 |
| `F11` / `F5` | 全屏 / 演示 |
| `Ctrl+W` / `Ctrl+Shift+T` | 关闭标签页 / 重新打开已关闭的标签页 |
| `Ctrl+Tab` / `Alt+1~9` | 下一个标签页 / 对应顺序或最后一个标签页 |
| `Alt` | 打开 · 关闭菜单栏 |
| `F1` | 快捷键列表 |

## 反馈与问题报告

- 问题反馈或功能建议请提交到 [GitHub Issues](https://github.com/sadadboy/BreezePDF-Reader/issues)。
- 提问时请附上 Windows 版本（例如 Windows 11）以及出问题的 PDF 类型（扫描件、加密文档等），会很有帮助。
