<div align="center">

<img src="assets/banner.png" alt="ZyCaptcha - 万能验证码助手" width="100%" />

# ZyCaptcha · 万能验证码助手

**全类型网页验证码自动检测、离线文本识别与多平台求解浏览器扩展**

[![Version](https://img.shields.io/badge/version-v0.8.0-0f766e?style=flat-square)](https://github.com/Freedonull/ZyCaptcha/releases/latest)
[![Browsers](https://img.shields.io/badge/Chrome%20%7C%20Edge%20%7C%20Firefox-MV3%20%2F%20MV2-2563eb?style=flat-square)](https://github.com/Freedonull/ZyCaptcha/releases/latest)
[![CAPTCHAs](https://img.shields.io/badge/支持验证码-14%20种-059669?style=flat-square)](#支持矩阵)
[![Privacy](https://img.shields.io/badge/隐私-无后端%20%7C%20零遥测-475569?style=flat-square)](https://freedonull.github.io/ZyCaptcha/privacy.html)

[立即下载 v0.8.0](https://github.com/Freedonull/ZyCaptcha/releases/latest) · [完整使用手册](docs/user-guide.md) · [页面自动化 SDK](docs/sdk.md) · [隐私政策](https://freedonull.github.io/ZyCaptcha/privacy.html)

</div>

---

## 核心亮点

- **14 种主流验证码全覆盖**：reCAPTCHA V2/V3（含企业版与 invisible）、hCaptcha、Cloudflare Turnstile、Cloudflare 5 秒盾、FunCaptcha (Arkose)、GeeTest 极验 V3/V4、Amazon WAF、DataDome、MTCaptcha、Friendly Captcha、文本/图片验证码。
- **文本验证码本地离线识别（免费）**：内置 ONNX 离线模型与 WebAssembly 推理引擎，无需 API Key 即可本地识别数字、字母、字母数字与算术题（如 `8x7=?` → `56`），单张耗时约 10–40ms。
- **Cloudflare Turnstile 免费仿真点击**：内置不消耗打码平台余额的免费路径，也可按需配置失败自动回退至指定付费平台。
- **5 家主流打码平台自由组合**：支持 **YesCaptcha、2Captcha、CapSolver、EzCaptcha、CaptchaRun**，按验证码类型独立分配最优平台，自备 Key 直连平台接口，扩展本身完全免费且不收抽成。
- **精细控制与零意外扣费**：首次安装默认仅自动处理免费的文本本地识别与 Turnstile 免费点击，付费类型保持手动确认；支持逐项切换自动/手动、配置轮询超时与打码代理。
- **页面自动化 SDK & 批量预置**：支持 Playwright / DrissionPage 页面脚本直接检测、求解、读写配置与查余额；支持 `config.json` 预置部署，适配指纹浏览器与自动化集群。
- **隐私本地化**：无开发者后端、无需注册账号、不收集任何统计或遥测数据，所有配置与 API Key 仅保存在浏览器本地 `chrome.storage.local`。

---

## 界面预览

| 14 种验证码统一管理 | 5 家打码平台灵活配置 | 回退策略、代理与自动化 SDK |
| :---: | :---: | :---: |
| ![14 种验证码总览](assets/screenshot-1-overview.png) | ![5 家打码平台配置](assets/screenshot-2-platforms.png) | ![高级配置与自动化 SDK](assets/screenshot-3-settings.png) |

---

## 下载与安装

前往 **[GitHub Releases](https://github.com/Freedonull/ZyCaptcha/releases/latest)** 下载对应浏览器的压缩包：

| 浏览器 | 安装包 | 说明 |
|---|---|---|
| **Chrome / Edge / Brave 等 Chromium 浏览器** | `zy-captcha-0.8.0-chrome.zip` | Manifest V3，包含本地离线 OCR 模型与全部完整能力 |
| **Firefox** | `zy-captcha-0.8.0-firefox.zip` | Manifest V2（无本地离线 OCR，文本验证码需配合打码平台使用） |

### 手动加载步骤（Chrome / Edge）

1. 从 [Releases](https://github.com/Freedonull/ZyCaptcha/releases/latest) 下载 `zy-captcha-0.8.0-chrome.zip` 并**解压**到本地目录；
2. 在浏览器地址栏打开 `chrome://extensions`（Edge 打开 `edge://extensions`）；
3. 打开右上角/左侧的 **「开发者模式」**；
4. 点击 **「加载已解压的扩展程序」**，选择刚刚解压出来的文件夹即可；
5. 点击浏览器工具栏的 ZyCaptcha 图标打开弹窗：免费类型（文本本地识别 / Turnstile 免费点击）装好即用；其余类型在「平台」Tab 填入你的打码平台 API Key 即可使用。

> **Firefox 临时加载**：解压 `zy-captcha-0.8.0-firefox.zip` → 打开 `about:debugging#/runtime/this-firefox` → 点击「临时载入附加组件」→ 选择解压目录中的 `manifest.json`。

---

## 支持矩阵

| 验证码类型 | 本地 / 免费 | YesCaptcha | 2Captcha | CapSolver | EzCaptcha | CaptchaRun |
|---|:-:|:-:|:-:|:-:|:-:|:-:|
| 文本 / 图片验证码 | ✅ 本地离线 OCR | ✅ | ✅ | ✅ | — | ✅ |
| Cloudflare Turnstile | ✅ 免费仿真点击 | ✅ | ✅ | ✅ | ✅ | ✅ |
| reCAPTCHA V2 / V3（含企业版） | — | ✅ | ✅ | ✅ | ✅ | ✅ |
| hCaptcha | — | ✅ | ✅ | — | ✅ | ✅ |
| FunCaptcha (Arkose) | — | — | ✅ | — | ✅ | — |
| Cloudflare 5 秒盾 | — | — | — | ✅ | ✅ | ✅ |
| GeeTest 极验 V3 / V4 | — | — | ✅ | ✅ | — | ✅ |
| Amazon WAF | — | — | ✅ | ✅ | — | ✅ |
| DataDome | — | — | ✅ | ✅ | — | ✅ |
| MTCaptcha | — | — | ✅ | ✅ | — | ✅ |
| Friendly Captcha | — | — | ✅ | — | — | — |

---

## 文档导航

- **[完整使用手册（docs/user-guide.md）](docs/user-guide.md)**：快速开始、功能与配置全参考、代理支持说明、工作原理、常见问题与错误码速查
- **[页面自动化 SDK（docs/sdk.md）](docs/sdk.md)**：CustomEvent 协议、7 个接口入参与返回、DrissionPage / Playwright 完整代码示例
- **[隐私政策（PRIVACY.md）](PRIVACY.md)** / **[在线阅读](https://freedonull.github.io/ZyCaptcha/privacy.html)**：本地存储、第三方接口传输范围与权限说明

---

## 反馈与联系

如有使用问题或建议，欢迎在本仓库提交 [Issue](https://github.com/Freedonull/ZyCaptcha/issues)，或发送邮件至 `freedonull@gmail.com`。
