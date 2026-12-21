# Privacy Policy / 隐私政策 — ZyCaptcha

Last updated / 最后更新日期：2026-12-18

> **English** | [中文](#中文)

---

## English

### 1. Overview
**ZyCaptcha** is a browser extension that detects CAPTCHAs on web pages, solves standard text/image CAPTCHAs locally offline, and optionally sends other CAPTCHA tasks to a third-party CAPTCHA-solving service chosen and configured by the user.

- We operate **no backend server**, require **no account**, collect **no analytics or telemetry**, and **do not sell or share** user data with advertisers or data brokers.

### 2. Data Stored Locally
All extension settings are stored solely in your browser's local storage (`chrome.storage.local`):
- Enabled switches, interaction mode, per-CAPTCHA platform assignment, polling intervals, and language preference.
- Third-party solver API keys you enter (stored in plain text locally; never sent to the extension developer).
- Optional proxy settings and credentials you enter (stored in plain text locally; never sent to the extension developer).

You can inspect, export, reset, or clear this data at any time from the extension popup (**Settings → Reset to default**) or by uninstalling the extension.

### 3. Data Sent to Third-Party Services
No data is transmitted externally by default. Outbound requests occur **only when you explicitly enable a third-party solver platform, provide your own API key, and trigger a solve or balance check**.

Depending on the CAPTCHA type, the extension sends only the parameters required by the selected provider's API directly from your browser to that provider:
- Your API key for the selected provider (and the extension's developer integration ID, such as `softID` / `appId`, where supported).
- The URL of the page containing the CAPTCHA (`websiteURL` / `siteReferer`).
- Public CAPTCHA widget parameters (e.g., sitekey, version, action, challenge, enterprise payload, or CAPTCHA iframe URL).
- For image/text CAPTCHAs (only when local OCR is disabled or fallback-to-platform is explicitly enabled): the cropped CAPTCHA image (base64).
- For certain CAPTCHA types (e.g., DataDome): your browser's `User-Agent` string.
- If you enable solver proxy settings: the proxy host, port, and optional username/password.

Supported third-party providers (each governed by its own privacy policy):
- YesCaptcha (`https://api.yescaptcha.com`)
- 2Captcha (`https://api.2captcha.com`)
- CapSolver (`https://api.capsolver.com`)
- EzCaptcha (`https://api.ez-captcha.com`)
- CaptchaRun (`https://api.captcha-run.com`)

### 4. Local Offline OCR
When local text CAPTCHA recognition is enabled (default), inference runs entirely offline inside the browser's offscreen document using the bundled ONNX model and WebAssembly runtime. Images processed by local OCR do not leave your device unless you enable fallback to a third-party solver.

### 5. Permissions Used
- `storage`: Save and read your local configuration and API keys.
- `offscreen`: Run the bundled ONNX Runtime Web (WebAssembly) OCR engine offline in Manifest V3 (Service Workers have no DOM/Canvas).
- `debugger`: Attached temporarily to the active tab and immediately detached afterward, solely for (a) capturing a cropped cross-origin text CAPTCHA image when HTML Canvas is tainted, and (b) performing a user-configured simulated click on Cloudflare Turnstile checkboxes.
- Content script access (`<all_urls>`): Required because CAPTCHAs can appear on any website the user visits. The script stays idle when the extension or all CAPTCHA types are disabled.

### 6. Affiliate & Referral Links
The extension popup includes optional "Register" links to third-party CAPTCHA-solving platforms (some contain referral parameters) and may pass a developer integration identifier (`softID` / `appId`) on API requests. Links are opened only when you explicitly click them.

### 7. Remote Code
ZyCaptcha does **not** load or execute remotely hosted code. All JavaScript, WebAssembly binaries, and OCR model files are bundled inside the extension package.

### 8. Contact
If you have questions about this Privacy Policy, please contact: `freedonull@gmail.com`

---

## 中文

### 1. 概述
**ZyCaptcha（万能验证码助手）** 是一款浏览器扩展：检测网页上的验证码，默认通过内置离线模型识别文本/图片验证码，并在用户主动配置后，将其他类型的验证码任务发送至用户自选的第三方打码平台求解。

- 本扩展**无开发者后端服务器**、**无需注册账号**、**不收集任何统计或遥测数据**，**不向广告商或数据经纪商出售、共享用户数据**。

### 2. 本地存储的数据
所有配置均仅保存在你的浏览器本地存储（`chrome.storage.local`）中：
- 开关状态、交互模式、各验证码类型的平台分配、轮询参数、界面语言偏好。
- 你自行填入的第三方打码平台 API Key（在本地以明文保存，不会发送给扩展开发者）。
- 你自行填入的可选代理配置与凭据（在本地以明文保存，不会发送给扩展开发者）。

你可随时在扩展弹窗中（**配置 → 恢复默认**）清空数据，或通过卸载扩展彻底删除。

### 3. 发送至第三方服务的数据
默认情况下扩展不对外发送任何数据。**仅当你主动启用某个第三方打码平台、填入自己的 API Key 并触发识别或余额查询时**，浏览器才会直接向该平台 API 发送请求。

按验证码类型不同，仅发送平台接口所需的最小参数：
- 对应平台的 API Key（以及平台支持的开发者集成标识，如 `softID` / `appId`）。
- 验证码所在页面 URL（`websiteURL` / `siteReferer`）。
- 验证码组件的公开参数（如 sitekey、版本、action、challenge、enterprise payload 或验证码 iframe URL）。
- 文本/图片验证码图片（base64，仅在关闭本地识别或主动开启「本地失败回退平台」时发送）。
- 部分验证码类型（如 DataDome）所需的浏览器 `User-Agent`。
- 如你开启了「打码代理」，将随任务提交代理地址、端口及可选用户名/密码。

支持的第三方平台（数据处理受各平台自身隐私政策约束）：
- YesCaptcha（`https://api.yescaptcha.com`）
- 2Captcha（`https://api.2captcha.com`）
- CapSolver（`https://api.capsolver.com`）
- EzCaptcha（`https://api.ez-captcha.com`）
- CaptchaRun（`https://api.captcha-run.com`）

### 4. 本地离线 OCR
开启文本验证码本地识别（默认开启）时，推理完全在浏览器内置的 offscreen document 中使用随包分发的 ONNX 模型与 WebAssembly 离线运行。除非你主动开启「本地失败回退平台」，否则图片不会离开你的设备。

### 5. 权限说明
- `storage`：在本地保存与读取配置和 API Key。
- `offscreen`：在 Manifest V3 下运行内置的 ONNX Runtime Web（WebAssembly）本地离线 OCR 引擎（Service Worker 无 DOM/Canvas）。
- `debugger`：仅在以下两种场景临时附着当前标签页并在完成后立即断开（`detach`）：(a) 跨域文本验证码图片因 Canvas 同源限制无法读取像素时截取该图片区域；(b) 执行用户配置的 Cloudflare Turnstile 免费仿真点击。
- 内容脚本（`<all_urls>`）：由于验证码可能出现在用户访问的任意网站，需要在网页上下文检测与回填结果。全局关闭或全部类型关闭时不执行扫描与注入。

### 6. 推荐链接与开发者标识
弹窗中包含指向第三方打码平台的「去注册」链接（部分含邀请返佣参数），并在部分平台 API 请求中附带开发者标识（`softID` / `appId`）。注册链接仅在你主动点击时打开。

### 7. 远程托管代码
ZyCaptcha **不加载也不执行**任何远程托管代码。所有 JavaScript、WebAssembly 与 OCR 模型文件均完整打包在扩展包内。

### 8. 联系方式
如对本隐私政策有任何疑问，请联系：`freedonull@gmail.com`
