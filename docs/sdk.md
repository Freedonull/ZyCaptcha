# ZyCaptcha 页面自动化 SDK

供 **DrissionPage / Playwright** 等自动化工具在页面上下文中直接控制扩展：读写配置、查询余额、检测与识别验证码。

> 适用版本：v0.8.0。使用者向文档，无需阅读源码。

## 前置条件

1. 浏览器已加载 ZyCaptcha 扩展；
2. 在扩展弹窗「配置」Tab 打开 **自动化 SDK** 开关——SDK 默认关闭。

> **安全提示**：开启后，浏览器访问的**任何网页**的顶层脚本都能调用本 SDK，包括产生费用的 `solve` 与修改配置的 `config.set`。SDK 没有来源白名单，也没有确认机制。请仅在受控的自动化环境或专用浏览器 Profile 中开启。
>
> 由于 SDK 关闭时 `config.set` 同样被拒绝，**无法通过 SDK 自行开启 SDK**；只能通过界面开关或预置配置开启。

## 通道与作用域

页面与扩展通过 `document` 上的 CustomEvent 通信：

- 请求：`zy-captcha-request`，`detail = { id, action, payload }`
- 响应：`zy-captcha-response`，`detail = { id, ok, data?, error?, code? }`

| 项 | 说明 |
|---|---|
| `id` | 由调用方生成（自增即可），扩展只回显用于配对，不校验唯一性 |
| 作用域 | **仅顶层页面**。iframe 内没有 SDK 桥，调用不会有响应 |
| 超时 | 扩展不设超时；调用方自行控制。`solve` 的最长等待时间等于配置的「识别等待超时」（`polling.timeout`，默认 60 秒，从任务提交起算）。`click.turnstile` 通常数十秒 |
| 缺字段 | 请求缺少 `id` 或 `action` 时被静默忽略，不会有响应 |
| 可见性 | 响应事件任何顶层页面脚本都能监听，**SDK 不是保密通道**（见「安全与限制」） |

## 通用调用封装（粘贴到你的脚本里）

```js
/** 调用 ZyCaptcha SDK（Promise 形式）。以赋值语句定义全局函数，便于注入各类工具 */
window.zyCaptcha = function zyCaptcha(action, payload) {
  return new Promise((resolve) => {
    const id = (window.__zyCaptchaSeq = (window.__zyCaptchaSeq || 0) + 1);
    const onResp = (e) => {
      if (e.detail && e.detail.id === id) {
        document.removeEventListener('zy-captcha-response', onResp);
        resolve(e.detail);
      }
    };
    document.addEventListener('zy-captcha-response', onResp);
    document.dispatchEvent(new CustomEvent('zy-captcha-request', { detail: { id, action, payload } }));
    setTimeout(() => {
      document.removeEventListener('zy-captcha-response', onResp);
      resolve({ ok: false, error: 'TIMEOUT' });
    }, 120_000); // 按需调整：solve 轮询最长可达配置的识别超时
  });
};
```

把这段代码注入页面后即可调用。它是一条**赋值语句**而不是裸函数声明——DrissionPage 的 `run_js` 会把脚本包进函数体执行，Playwright 会把以 `function` 开头的字符串当作要调用的函数，裸函数声明在这两种工具下都不会成为页面全局函数。页面每次导航到新文档后需要重新注入（或用 Playwright 的 `add_init_script` 自动注入）。

## 接口总览

| action | 用途 | payload | 成功时 `data` | 是否受开关限制 |
|---|---|---|---|---|
| `ping` | 探活 | 无 | 无 | 不需要 SDK 开关 |
| `config.get` | 读配置（脱敏） | 无 | 配置对象 | 仅 SDK 开关 |
| `config.set` | 写配置（深合并） | 部分配置对象 | 合并后的脱敏配置 | 仅 SDK 开关 |
| `balance` | 查平台余额 | `{ platform }` | `{ platform, balance }` | 仅 SDK 开关 + 该平台有 Key |
| `detect` | 检测当前页验证码 | 无 | `[{ type, params }]` | 仅 SDK 开关 |
| `solve` | 识别指定验证码（付费） | `{ type, params }` | `{ token, platform, duration }` | SDK + 全局 + 类型 + 平台开关 |
| `click.turnstile` | Turnstile 免费仿真点击 | `{ dryRun? }` | `{ solved: true, method: 'simulated-click' }` | 仅 SDK 开关 |

> 错误响应的 `error` 是**字符串**（扩展自身的说明或平台原文），求解 / 余额查询类失败另带**错误码** `code`（见「错误响应格式」），脚本可据此区分「在创建任务之前被拦截（未扣费）」与「任务已提交后失败」。SDK 自身的参数错误（缺字段、非法配置值等）没有 `code`。

### ping — 探活

```js
await zyCaptcha('ping')            // { ok: true }
```

唯一不需要开启 SDK 的接口。SDK 未开启时，其余 action 均返回 `{ ok: false, error: 'SDK_DISABLED' }。

### config.get — 读配置（脱敏）

```js
await zyCaptcha('config.get')
// { ok: true, data: {
//   enabled, mode, sdkEnabled,
//   turnstileMode, turnstileFallback,
//   textCaptchaMode, textCaptchaLocalEnabled, textCaptchaFallback,
//   platforms: { yescaptcha: { configured, keyTail, enabled }, ... },
//   typePlatforms,
//   polling: { interval, timeout, maxRetries },
//   proxy: { enabled, type, host, port },     // username/password 不回传（值恒为空）
// } }
```

- API Key 只返回是否已配置（`configured`）与尾 4 位（`keyTail`；Key 长度不超过 4 时为空字符串）。
- 不返回扩展版本或预置版本。

### config.set — 写配置（白名单深合并）

```js
await zyCaptcha('config.set', {
  mode: 'auto',                                   // auto | free | manual
  enabled: true,                                  // 全局开关
  platforms: { yescaptcha: { apiKey: 'YOUR_KEY', enabled: true } },
  typePlatforms: { recaptcha_v2: { platform: 'yescaptcha', enabled: true } },
  polling: { interval: 5000, timeout: 60000, maxRetries: 1000 },
  proxy: { enabled: false, type: 'http', host: '', port: 0 },
  sdkEnabled: true,
  turnstileMode: 'click',                         // click | platform
  turnstileFallback: false,
  textCaptchaMode: 'auto',                        // auto | digits | letters | alphanumeric | arithmetic
  textCaptchaLocalEnabled: true,
  textCaptchaFallback: false,
})
// 返回合并后的脱敏配置（字段范围同 config.get）
```

- 可写的顶层字段即上例列出的 12 个，未知字段被忽略。
- `mode` 三个取值：`auto` 全部自动（含付费类型）；`free` 免费自动——只自动执行保证不产生平台费用的求解（Turnstile 免费点击、文本验证码本地识别，且未开启对应的失败回退），其余等待手动点击；`manual` 全部手动。判定规则见[使用手册 2.4](user-guide.md#24-交互模式)。
- `platforms`、`typePlatforms` 按平台/类型**二层合并**：只传某平台的 `apiKey` 不会丢掉它的 `enabled`。
- 写入立即落盘，无防抖。**写入前校验**：非法枚举、非正数的轮询参数、越界的代理端口、拼错的平台 / 类型名，整次拒绝并返回 `invalid config values: ...`（指出字段与原值），不落盘——同批里的合法值也不会写入。
- `polling.timeout` 是识别等待的总时长（从任务提交起算，含首次查询前的等待）；`polling.maxRetries` 只是查询次数的安全上限，默认 1000，正常使用不需要改。
- 保存后对**所有已打开的页面**立即生效并触发一次重新检测：页面上由扩展自动发起的求解若因配置问题（开关、Key 等）停止，会随即重试，无需刷新页面。
- 可以在一次调用中把 `sdkEnabled` 设为 `false`；本次响应仍会返回，之后的请求被拒绝。
- 写入后 `config.get` 不会回显新 Key，只能看到 `keyTail`。

### balance — 查询平台余额

```js
await zyCaptcha('balance', { platform: 'yescaptcha' })
// { ok: true, data: { platform: 'yescaptcha', balance: 123.45 } }
```

- `platform` 必填，否则返回 `payload.platform required`。
- 只要求该平台已填 Key；**不检查**全局开关、平台启用状态。平台未填 Key 时返回 `API Key 未配置: xxx`（`code: 'E001'`）。
- 查询失败返回平台错误消息或 `balance query failed`。

### detect — 检测当前页面的验证码（不解题、不花钱）

```js
await zyCaptcha('detect')
// { ok: true, data: [ { type: 'recaptcha_v2', params: { websiteURL, websiteKey, ... } }, ... ] }
```

- 返回当前页面所有检测到的验证码（按内部顺序），每项 `{ type, params }`。
- 不解题、不注入、不显示浮层、不检查全局/类型/平台开关。
- 若此前未注入检测脚本（例如该类型关闭或全局关闭），依赖初始化参数的检测可能拿不到结果；DOM/iframe 路径仍可能返回。
- 推荐流程：先 `detect` 拿到现成 `params`，再交给 `solve`。

### solve — 识别指定验证码（消耗平台余额）

```js
await zyCaptcha('solve', {
  type: 'recaptcha_v2',
  params: {
    websiteURL: location.href,
    websiteKey: '6Le-wvkSAAAAAPBMRTvw0Q4Muexq9bi0DJwx_mJ-',
    version: 'v2',
    enterprise: false,
    invisible: false,
  },
})
// { ok: true, data: { token: '...', platform: 'yescaptcha', duration: 5231 } }
```

**行为约定：**

- 遵守全局 / 类型 / 平台三级开关：关闭时在创建任务之前返回（`code` 依次为 `E011` / `E010` / `E009`），不发起平台请求、不扣费。
- 只按配置的类型→平台分配使用一个平台，**没有自动换平台**；当前分配的平台不支持该类型时返回 `Platform xxx does not support captcha type xxx`。
- 与页面自动识别共享并发去重：同一标签页内，类型与全部求解参数（页面地址、公钥、challenge、action 等）都相同的**同时进行中**请求会合并为一次付费请求；请求结束后再调用会重新计费。
- `duration` 为毫秒，包含创建任务、首轮等待与轮询全过程，不是纯平台耗时。
- 与页面流程的差异见文末对照表；失败响应带错误码 `code`，按它判断平台任务是否已创建（见「错误响应格式」）。

**`params` 结构（按类型）：**

| 类型 | 必填 | 可选 |
|---|---|---|
| `recaptcha_v2` / `recaptcha_v3` / `recaptcha_v2_enterprise` / `recaptcha_v3_enterprise` | `websiteURL`、`websiteKey`、`version`（`'v2'`/`'v3'`）、`enterprise`、`invisible` | `pageAction`（仅 V3 / 企业版 V3 发送）、`enterprisePayload`（仅企业版 V2 发送，EzCaptcha 除外）、`callback` |
| `hcaptcha` | `websiteURL`、`websiteKey` | `callback` |
| `turnstile` | `websiteURL`、`websiteKey` | `action`、`cData`（是否发送因平台而异，YesCaptcha 不发送）、`callback` |
| `funcaptcha` | `websiteURL`、`websitePublicKey` | `blob`、`callback`（`data` 当前版本不发送） |
| `cloudflare_challenge` | `websiteURL`、`websiteKey`（仅用于扩展内部去重/日志，不发平台） | 无（`metadata` 当前版本不发送） |
| `geetest` | `websiteURL`、`gt`、`challenge` | `version: 4`、`apiServer`、`callback` |
| `amazon_waf` | `websiteURL`、`websiteKey` | `iv`、`context` |
| `datadome` | `websiteURL`、`captchaUrl` | `userAgent`（不传则用扩展所在浏览器的 UA）；`proxyInfo` 当前版本不生效，代理请用扩展全局配置 |
| `mtcaptcha` / `friendly_captcha` | `websiteURL`、`websiteKey` | `callback` |
| `text_captcha` | `websiteURL`、`imageBase64`（data URL 或纯 base64）、`mode` | `maxLength`（仅 2Captcha 任务会带上） |

> `callback` 只用于扩展自身的页面回填，不会发送给打码平台；SDK 的 `solve` 不做回填，因此该字段对 SDK 调用没有作用。
>
> **代理前置条件**：`cloudflare_challenge` 与 `datadome` 在部分平台上要求先在扩展中开启打码代理，否则在本地直接报错、不发起请求（哪些组合见[使用手册 · 代理支持情况](user-guide.md#74-代理支持情况)），返回 `Task ... requires a proxy ...`。

**文本验证码示例**（`solve` 走平台 ImageToText，不经过本地 OCR）：

```js
await zyCaptcha('solve', {
  type: 'text_captcha',
  params: {
    websiteURL: location.href,
    imageBase64: document.querySelector('#captchaImg').src, // data URL 或纯 base64
    mode: 'digits',   // auto | digits | letters | alphanumeric | arithmetic
    maxLength: 4,     // 可选：结果长度约束
  },
})
// { ok: true, data: { token: '1085', platform: '2captcha', duration: 3120 } }
```

- `mode` 合法值为 `auto` / `digits` / `letters` / `alphanumeric` / `arithmetic`；平台任务只对 `digits` 生效（映射为数字约束），其余取值不改变发给平台的请求。
- `imageBase64` 为空时返回 `文本验证码图片为空（跨域且区域截图未成功），无法提交平台`（`code: 'E006'`）。

> 注意：页面内的「开始识别」按钮与页面自动识别（自动模式 / 免费自动模式）使用**本地 ONNX 模型**（免费、不进 `solve` 通道）；SDK 的 `solve('text_captcha')` 直接走所选平台的 ImageToText 任务，按次计费，且受平台开关约束。

### click.turnstile — Turnstile 免费仿真点击

```js
await zyCaptcha('click.turnstile')
// 成功: { ok: true, data: { solved: true, method: 'simulated-click' } }
// 失败: { ok: false, error: 'click solve outcome: no-widget' }        // 页面没有可见 widget
//       { ok: false, error: 'click solve outcome: widget-vanished' }  // 点击后 widget 消失
//       { ok: false, error: 'click solve outcome: rejected' }         // 5 轮均未通过
```

- 经浏览器调试接口发送带人类轨迹的真实鼠标事件，最多 5 轮，每轮点击后最多等 10 秒。
- 通过时由页面自身写入 token；**不写响应框、不调用回调**。
- 只要求 SDK 开关：**不受**全局开关、Turnstile 类型开关、`turnstileMode`/`turnstileFallback` 影响。
- 只在顶层页面的小部件上可靠；iframe 内坐标未换算。
- 点击期间浏览器顶部会出现「正在调试此浏览器」横幅。
- `payload.dryRun` 是调试参数（`'attach-only'` / `'move-only'`），仅用于开发诊断，正常调用不要传。

## 错误响应格式

所有失败响应统一为：

```js
{ id, ok: false, error: '错误消息字符串', code: 'E009' }   // code 仅求解 / 余额查询类失败带，其余场景省略
```

`error` 是扩展自身的说明或平台原文；`code` 是扩展错误码，供脚本按类别分支。**判断能否直接重试看最后一列**：任务未创建时重试不会再产生费用；任务已创建时（尤其 `E005`）重试等于再买一次。

| `code` | 含义 | 典型 `error` | 平台任务 |
|---|---|---|---|
| `E011` | 扩展全局开关已关闭 | `扩展全局已关闭` | 未创建 |
| `E010` | 该验证码类型已关闭 | `验证码类型 xxx 已关闭` | 未创建 |
| `E009` | 该类型分配的平台未启用 | `平台 xxx 已关闭` | 未创建 |
| `E001` | 平台 Key 未配置或无效 | `API Key 未配置: xxx`、`ERROR_KEY_DOES_NOT_EXIST`、`ERROR_WRONG_USER_KEY`、`HTTP 401/403 from xxx` | 未创建（Key 中途失效、错误出现在结果查询阶段的情况除外） |
| `E002` | 平台余额不足 | `ERROR_ZERO_BALANCE` | 未创建 |
| `E006` | 请求或配置被拒：平台不支持该类型、任务必须带代理、图片为空、平台以参数 / 代理 / IP 错误拒绝 | `Platform xxx does not support captcha type xxx`、`Task ... requires a proxy ...`、`ERROR_IP_BLOCKED`、`ERROR_WRONG_PROXY_FORMAT`、`HTTP 400 from xxx` | 多数未创建（错误出现在结果查询阶段的情况除外） |
| `E003` | 网络错误，或平台繁忙 / 网关错误 | `Network error: ...`、`Invalid JSON response from xxx`、`HTTP 5xx/429 from xxx`、`ERROR_NO_SLOT_AVAILABLE`、`Poll aborted after 3 consecutive query failures: ...` | 不确定：创建请求失败时未创建；结果查询连续 3 次失败时已创建 |
| `E004` | 平台无法解出（含 sitekey 无效、任务类型不支持） | `ERROR_CAPTCHA_UNSOLVABLE`、`ERROR_SITEKEY_NOT_FOUND` 等平台原文 | 已创建 |
| `E005` | 等待结果超时 | `Polling timed out after 60000ms`、`ERROR_RECAPTCHA_TIMEOUT` | 已创建，平台侧可能仍在解题 |
| `E007` | 平台返回的结果为空 | `Token extraction returned empty` | 已创建 |
| `E008` | 未知错误：平台返回了未识别的错误码，或扩展内部异常 | 平台原文或异常消息 | 不确定 |

没有 `code` 的失败（SDK 自身的参数与状态错误）：

| 消息 | 场景 |
|---|---|
| `SDK_DISABLED` | SDK 未开启 |
| `unknown action: xxx` | action 不在 7 个合法值内 |
| `payload.platform required` | `balance` 缺少平台 |
| `payload.type and payload.params required` | `solve` 缺少类型或参数 |
| `invalid config values: ...` | `config.set` 含非法值，整次未写入（`...` 列出字段与原值） |
| `balance query failed` / `solve failed` | 失败且没有拿到任何错误消息 |
| `click solve outcome: ...` | 免费点击未通过 |

示例：

```js
// 平台未启用：在创建任务之前被拦截，带 code
await zyCaptcha('solve', { type: 'recaptcha_v2', params: { /* ... */ } })
// { ok: false, error: '平台 yescaptcha 已关闭', code: 'E009' }

// 按「任务是否已创建」决定要不要重试
if (!res.ok && ['E009', 'E010', 'E011'].includes(res.code)) { /* 修正配置后可直接重试 */ }
if (!res.ok && ['E004', 'E005', 'E007'].includes(res.code)) { /* 已提交平台，重试会重新计费 */ }
```

页面上同一时刻显示的中文说明与 `code` 的对应关系见[使用手册 · 错误信息速查](user-guide.md#附录错误信息速查)。

## DrissionPage 示例

```python
from DrissionPage import Chromium

# 占位：把上面「通用调用封装」代码块的全文原样粘贴进这个字符串
ZY_CAPTCHA_HELPER = """window.zyCaptcha = function zyCaptcha(action, payload) {
  ……（此处为「通用调用封装」全文）
};"""

browser = Chromium('127.0.0.1:9222')
tab = browser.latest_tab
tab.get('https://www.google.com/recaptcha/api2/demo')

tab.run_js(ZY_CAPTCHA_HELPER)   # 注入封装（每次导航到新页面后需重新注入）

print(tab.run_js('return zyCaptcha("ping")'))
print(tab.run_js('return zyCaptcha("detect")'))

# 解题（消耗余额；token 不会自动回填，需自行处理）
result = tab.run_js('''
  return zyCaptcha("solve", { type: "recaptcha_v2",
    params: { websiteURL: location.href, websiteKey: "6Le-wvkSAAAAAPBMRTvw0Q4Muexq9bi0DJwx_mJ-",
              version: "v2", enterprise: false, invisible: false } })
''')
print(result)
```

> `run_js` 会等待脚本返回的 Promise：**直接 `return` Promise 即可，不要写 `return await`**——`run_js` 把脚本包进同步函数执行，`await` 会报语法错误（DrissionPage 4.1 实测）。

## Playwright 示例

```python
from playwright.sync_api import sync_playwright

# 占位：把上面「通用调用封装」代码块的全文原样粘贴进这个字符串
ZY_CAPTCHA_HELPER = """window.zyCaptcha = function zyCaptcha(action, payload) {
  ……（此处为「通用调用封装」全文）
};"""

with sync_playwright() as p:
    ctx = p.chromium.launch_persistent_context(
        './user-data',
        headless=False,
        channel='msedge',
        args=[
            '--disable-extensions-except=./.output/chrome-mv3',
            '--load-extension=./.output/chrome-mv3',
        ],
    )
    page = ctx.new_page()
    # 封装随本页面之后新加载的文档自动注入（须在导航前注册）；
    # 对整个上下文生效可用 ctx.add_init_script；对已打开的页面可直接 page.evaluate(ZY_CAPTCHA_HELPER)
    page.add_init_script(script=ZY_CAPTCHA_HELPER)
    page.goto('https://www.google.com/recaptcha/api2/demo')

    print(page.evaluate('zyCaptcha("ping")'))
    print(page.evaluate('zyCaptcha("detect")'))

    token = page.evaluate('''zyCaptcha("solve", { type: "recaptcha_v2",
        params: { websiteURL: location.href, websiteKey: "6Le-wvkSAAAAAPBMRTvw0Q4Muexq9bi0DJwx_mJ-",
                  version: "v2", enterprise: false, invisible: false } })''')
    print(token)
```

> - 表达式字符串**不要以 `await` 开头**：Playwright 的字符串表达式不支持顶层 `await`，写 `zyCaptcha("detect")` 或 `() => zyCaptcha("detect")` 即可，返回的 Promise 会被自动等待。
> - Chrome 稳定版 M136+ 会忽略 `--load-extension` 等参数；示例使用 Edge（`channel='msedge'`），也可改用 Playwright 自带的 Chromium。

## 与页面自动识别流程的差异

| 能力 | 页面浮层流程 | SDK |
|---|---|---|
| 受交互模式（自动 / 免费自动 / 手动）影响 | 是 | 否 |
| Turnstile 先尝试免费点击 | 是（按配置） | 否（`solve` 直接付费；`click.turnstile` 单独调用） |
| 自动回填 token | 是 | 否 |
| 页面内成功/失败熔断 | 是 | 否 |
| 并发去重 | 是 | 是（共享） |
| 结果展示 | 右下角浮层 | 仅响应 |
| 失败时的信息 | 浮层显示中文说明与下一步（不含错误码） | 原始消息 `error` + 错误码 `code` |
| 失败后是否自动重试 | 自动触发的求解按类别：仅网络 / 平台临时故障重发 1 次；配置问题在改配置后重试。手动点击可反复尝试 | 不重试，由脚本决定 |

## 安全与限制

- SDK **默认关闭**；开启后任何顶层页面脚本都能调用，包括花费余额的 `solve` 与修改配置的 `config.set`。
- `config.get` / `config.set` 的返回值不包含 API Key 明文与代理密码。
- 扩展没有为 SDK 提供超时、取消、任务查询或进度事件；调用方超时后，扩展侧已发起的付费任务不会取消。
- 响应通过页面 `document` 上的 `zy-captcha-response` 事件返回；**任何顶层页面脚本都能监听该事件，看到其他调用者的响应（包括 `solve` 返回的 token）**。如需隔离，请使用专用浏览器 Profile。
- 余额与求解结果以平台返回为准；扩展不做二次校验。
