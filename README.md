# Minecraft 网易版存档解密工具（NetEaseMC-Decryptor）

> 完全运行在浏览器中的网易版《我的世界》加密存档解密工具——**零安装、零上传、完全开源**。

[![License: GPLv3](https://img.shields.io/badge/License-GPLv3-blue.svg)](https://www.gnu.org/licenses/gpl-3.0)

## 项目简介

本项目是一款纯浏览器端的网易版 Minecraft 存档解密工具：无需安装任何软件，也无需将存档上传至服务器，所有解密操作均在本地完成，代码完全开源（GPL-3.0）。

## 功能特性

- **完全本地解密** - 所有解密操作均在浏览器内完成，文件不会上传到任何服务器
- **双模式支持** - 支持 ZIP 文件上传与文件夹直接解密两种方式
- **直接上传整个存档** - 无需手动提取 `db` 目录，上传整个存档 ZIP 即可自动识别并解密
- **一键解密** - 界面简洁，支持拖拽上传，一键完成解密
- **响应式设计** - 适配桌面与移动设备，并针对大屏幕优化字体与留白
- **多语言支持** - 提供中文（`index.html`）与英文（`index_EN.html`）页面

## 支持范围

- 网易版 Minecraft 加密存档（ZIP 格式）
- 包含 `CURRENT` 与 `MANIFEST` 文件的存档文件夹
- 实测支持 `3.3.35.270123` 及以下版本的网易版 Minecraft 加密算法

## 安装与运行

### 在线使用（零安装）

1. 中文版：直接访问 [https://mc.hm0.top/](https://mc.hm0.top/)
2. English: Visit [https://en.mc.hm0.top/](https://en.mc.hm0.top/) (English version)

> 英文页面由 DeepSeek 机器翻译生成，项目方不对机器翻译产生的任何错误或歧义承担责任。
> Please be advised that this English page has been machine-translated using DeepSeek. The project provider assumes no liability for any errors or ambiguities arising from the machine translation.

### 本地运行

**前置要求**：任意现代浏览器（推荐最新版 Chrome、Edge 或 Firefox），无需额外运行环境。

```
https://github.com/ihaiming/NetEaseMC-Decryptor/archive/refs/heads/main.zip
```

下载后直接打开压缩包内的 `index.html`（中文）或 `index_EN.html`（English）即可使用。

## 使用方法

### 方法一：ZIP 文件解密（推荐）

1. 将整个网易版 MC 存档文件夹压缩为 ZIP 文件
2. 将 ZIP 拖入上传区域，或点击「选择ZIP文件」按钮
3. 点击「开始解密」按钮
4. 下载解密后的完整存档包，可直接使用

### 方法二：文件夹解密（实验性）

1. 确保使用 Chrome / Edge 86+ 等现代浏览器
2. 点击「选择文件夹」按钮
3. 选择包含 `CURRENT` 和 `MANIFEST` 文件的存档文件夹
4. 点击「开始解密」按钮

> **注意**：此方式会直接覆盖原文件，请务必先备份存档（尤其是 `db` 目录）。

## 配置说明

本项目为纯前端静态页面，**无需任何配置**：无配置文件、环境变量或构建步骤，打开页面即可使用。

## 注意事项

- 使用文件夹解密功能会直接覆盖原文件，请务必备份存档，特别是 `db` 目录
- 解密过程完全在浏览器本地进行，文件不会上传到任何服务器
- 如果解密失败，请检查存档是否为有效的网易版加密存档
- 建议使用最新版本的 Chrome、Edge 或 Firefox 浏览器

## 浏览器兼容性

| 浏览器 | ZIP 文件解密 | 文件夹解密 |
|--------|-------------|------------|
| Chrome | 完全支持 | 完全支持 |
| Edge   | 完全支持 | 完全支持 |
| Firefox| 完全支持 | 部分支持 |
| Safari | 完全支持 | 部分支持 |
| 其他浏览器 | 基本支持 | 不支持 |

> 说明：“其他浏览器”指在 Android 上**直接调用系统 WebView** 的浏览器，例如 Via、X 浏览器（Xbext 浏览器）等同类浏览器，或安装包体积小于 100MB 的浏览器。即使将 Android System WebView 更新至 **157.0.0.0** 以上，这类浏览器仍无法实现文件夹解密。原因是：WebView 不支持 **File System Access API** 等文件系统访问能力，且绝大多数极简浏览器也未集成或适配相关文件系统访问 API。因此，**仅升级 WebView 无法解决该问题**。

## 技术栈

- **前端框架**：原生 HTML5 / CSS3 / JavaScript
- **文件处理**：JSZip 3.10.1
- **加密算法**：XOR 异或解密
- **UI 设计**：Material Design 3
- **字体**：Google Fonts - Roboto

## 其他开源实现与选型

除本项目外，社区还存在其他优秀实现，为使用者提供多样化选择。您可以根据使用场景和技术偏好，选择最合适的工具：

| 对比维度 | [网页前端版（本项目）](https://github.com/ihaiming/NetEaseMC-Decryptor) | [C 语言工具](https://github.com/Carbonateds/MCWorld-Converter) | [Java 版工具](https://github.com/Jerbvsjhs/NeteaseMcDencrypter) | [NodeJS 版工具](https://github.com/HTMonkeyG/XOR-MC-Archive-Decrypt) |
| :--- | :--- | :--- | :--- | :--- |
| **适合人群** | 所有用户，尤其临时使用、注重隐私或非 Windows 用户 | 熟悉命令行、追求极简执行的 Windows 用户 | 需要批量处理或希望集成到其他程序的开发者/高级用户 | 习惯 Node.js 环境、喜欢脚本化或轻量集成的开发者 |
| **核心优势** | 零安装、零部署，浏览器打开即用；文件在本地处理，不上传 | 单文件可执行，无运行时依赖，原生性能 | 功能完整，提供编程接口，适合自动化调用 | 基于 Node.js，易安装、跨平台；可作为模块嵌入 JS/TS 项目 |
| **平台要求** | 任何现代浏览器（Windows、macOS、Linux、Android、iOS、ChromeOS 等） | Windows（或可在 Linux/macOS 编译） | 需要 Java 运行环境 | 需要 Node.js 环境 |
| **推荐场景** | 临时、一次性解密；在受限电脑上使用、不想安装软件或跨平台使用 | 在 Windows 上快速解密单个存档；偏好原生程序的速度与独立性 | 批量解密大量存档；集成到服务器、插件或其他 Java 程序 | 使用脚本快速处理，在已有 Node.js 环境中调用；作为 JS/TS 项目依赖 |

**快速选择推荐**：

- 追求**便捷、安全、零依赖** → 选 **网页前端版（本项目）**
- 在 **Windows** 上偏好**轻量命令行工具** → 选 **C 语言工具**
- 需要**批量处理或二次开发** → 选 **Java 版工具**
- 习惯 **Node.js 生态**、希望脚本化/模块化集成 → 选 **NodeJS 版工具**

## 分支版本说明

本项目是基于 [AS5L 的原项目](https://github.com/AS5L/AS5L.github.io) 核心算法进行二次开发的**独立维护分支版本**。在原项目提供的基础解密功能之上，本分支重点进行了**全面化的重构**，增强了**安全性、用户体验、错误处理和多语言支持**。

## 工作原理

1. **读取存档**：解析 ZIP 文件或文件夹结构
2. **定位加密文件**：自动识别存档结构，在压缩包中定位 `CURRENT` 和 `MANIFEST` 文件所在目录
3. **识别加密**：检查 `CURRENT` 文件的特定加密头（`0x80, 0x1D, 0x30, 0x01`）
4. **生成密钥**：结合 `MANIFEST` 文件名生成解密密钥
5. **文件解密**：使用异或算法逐文件解密
6. **完整打包**：将解密后的文件与原压缩包中的其他文件重新打包，输出可直接使用的完整存档

## 项目结构

```text
NetEaseMC-Decryptor/
├── index.html              # 中文版主页面
├── index_EN.html           # 英文版主页面
├── terms.md                # 中文用户协议
├── terms.html              # 中文用户协议（HTML）
├── terms_EN.md             # 英文用户协议
├── terms_EN.html           # 英文用户协议（HTML）
├── privacy.md              # 中文隐私政策
├── privacy.html            # 中文隐私政策（HTML）
├── privacy_EN.md           # 英文隐私政策
├── privacy_EN.html         # 英文隐私政策（HTML）
├── CHANGELOG.md            # 更新日志
├── LICENSE                 # GPL-3.0 许可证
└── README.md               # 说明文档
```

## 用户协议与隐私政策

为明确使用者权利义务并规避法律风险，本项目附带以下文件（均同时提供 Markdown 与 HTML 版本）：

| 语言 | 用户协议 | 隐私政策 |
|------|---------|---------|
| 中文 | [用户协议](terms.md) | [隐私政策](privacy.md) |
| English | [Terms of Use](terms_EN.md) | [Privacy Policy](privacy_EN.md) |

- **用户协议 / Terms of Use**：规定使用本工具的条件、禁止行为、免责声明、责任限制等。
- **隐私政策 / Privacy Policy**：说明本工具如何收集、处理和保护信息。核心原则是：**所有操作均在浏览器本地完成，存档文件不会上传至任何服务器**。

> **使用、修改或分发本工具即表示您已阅读并同意上述文件的内容。** 若您未满 18 周岁，请在监护人陪同下阅读。
> **若您不阅读上述文件，或阅读后不接受其任何条款，请立即停止使用本工具。**
>
> **By using, modifying, or distributing this tool, you acknowledge that you have read and agreed to the contents of the above documents.** If you are under 18, please read them under the guidance of a guardian.
> **If you do not read the above documents, or do not accept any of their terms after reading, please stop using this tool immediately.**

若涉及修改或分发，请一并遵守 GPL-3.0 许可证。
If you modify or distribute this project, you must also comply with the GPL-3.0 license.

## 更新日志

最新变更请参阅 [CHANGELOG.md](CHANGELOG.md)。

## 贡献

欢迎提交 Issue 和 Pull Request 来改进这个项目：

1. Fork 本仓库
2. 创建功能分支：`git checkout -b feature/amazing-feature`
3. 提交更改：`git commit -m 'Add some amazing feature'`
4. 推送到分支：`git push origin feature/amazing-feature`
5. 发起一个 Pull Request

## 许可证

本项目基于 **GNU 通用公共许可证第三版（GNU General Public License v3.0，简称 GPL-3.0）** 开源，完整条款见 [LICENSE](LICENSE)。

> 注意：本工具按“原样”提供，不附带任何明示或默示担保。使用本工具产生的任何风险由使用者自行承担。

## 致谢

- 感谢 JSZip 库提供的优秀文件处理能力
- 感谢所有参与测试和反馈的使用者
- 感谢开源社区的支持和贡献
- 特别感谢 **AS5L** 提供的核心解密算法

## 联系方式

如有问题或建议，请通过以下方式联系：

- 提交 [Issue](https://github.com/ihaiming/NetEaseMC-Decryptor/issues)
- 更多方式：[https://hm0.top/start-page.html](https://hm0.top/start-page.html)

## 支持项目

如果这个项目对你有帮助，请给它一个 **⭐Star**！这是对我们最大的鼓励。
