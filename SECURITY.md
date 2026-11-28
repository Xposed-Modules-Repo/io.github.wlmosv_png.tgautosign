# 安全报告

## 报告方式

如果你发现了一个安全问题，请**私下**告知，不要先在公开 Issue 中披露。

1. **首选**：GitHub 的 [私密漏洞报告](https://github.com/wlmosv-png/TGAutoSign/security/advisories/new)（Security Advisory）。
2. **备选**：Telegram 群组 [@TGAutoSign](https://t.me/+V2Oyu8pSubs4ZjE0) 私聊作者。

请勿在公开 Issue、Discussion 或群聊里讨论未修复的问题。

## 处理流程

1. 收到报告后尽快确认收到，**3 个工作日内**开始评估。
2. 评估完成后与你沟通修复方案与预期时间。
3. 修复完成、新版本发布前，不公开漏洞细节。
4. 修复版本发布并确认生效后，与你协调公开披露的时间与方式。

## 本项目的威胁模型

TGAutoSign 是一个运行在 Telegram 进程内的 LSPosed 模块。这个形态决定了它的安全边界与普通 App 不同，评估问题时请以此为背景：

### 模块拥有的能力

- 读取 Telegram 进程内的消息对象（`TLRPC$Message` 等）
- 反射调用 Telegram 内部 API（发送消息、读取会话）
- 访问 Telegram 的私有存储目录

**这是 LSPosed 注入的固有结果，不是本模块的设计选择。** 任何注入 Telegram 的模块都具备同等能力。

### 模块不做的防护

- ❌ **不防止 Telegram 自身被攻破**。如果攻击者已能控制 Telegram 进程，模块的存在不增加也不减少风险。
- ❌ **不加密本地状态**。签到状态写在 Telegram 私有目录，依赖 Android 的沙箱隔离。设备已被 root 且攻击者有 root 权限时，这些数据可被读取 —— 但它们本身不含敏感内容（见 [PRIVACY.md](PRIVACY.md)）。
- ❌ **不验证 Telegram APK 签名**。模块按包名与标志类判定宿主，不校验签名。若有人用同包名的重打包版本，模块会照常注入。

### 模块主动做的防护

- ✅ **更新检查走 HTTPS**，且不携带任何签到数据。
- ✅ **不执行远端下发的代码**。模块没有任何动态加载或热更新机制。
- ✅ **反射失败时明确报错而非静默降级**。宿主符号解析失败会输出「宿主未适配」并停用数据与事件功能，不会用错类名硬跑。
- ✅ **不写 Telegram 自己的配置**。模块只读写自己的 `tg_autosign_gen` 偏好文件，不修改 Telegram 的任何设置。

## 已知的非安全问题

以下情况**不属于**安全漏洞，请勿作为漏洞报告：

| 现象 | 原因 |
|---|---|
| 模块能读到我的聊天记录 | 这是 Xposed 模块的固有能力，见 [PRIVACY.md](PRIVACY.md)。模块只用其中极小一部分。 |
| 有 root 权限就能看到我的签到目标 | 有 root 就能看到一切。签到目标不含敏感信息。 |
| 重打包的 APK 也能装 | 请用官方 Release 的 sha256 校验，见 README |
| 第三方站点提供的「修改版」 | 非官方分发，不在支持范围 |

## 供应链

- 官方 APK 只在两个地方发布：
  - [Xposed-Modules-Repo/io.github.wlmosv_png.tgautosign](https://github.com/Xposed-Modules-Repo/io.github.wlmosv_png.tgautosign/releases)
  - [wlmosv-png/TGAutoSign](https://github.com/wlmosv-png/TGAutoSign/releases)
- 每个 Release 附带 `sha256sum.txt`。
- 签名证书 SHA-256：`af5524cd554ae6ede3ec2747c7bed159b09bc4f6a43244a68b4622e9463225c8`，自 v1.0 未变。
- 若你下载的 APK 指纹不一致，**不要安装**。

## 依赖

模块本体不引入第三方运行时库（无 OkHttp、无 Gson、无统计 SDK）。所有 JSON 解析用 Android 内置 `org.json`，HTTP 用 `HttpURLConnection`。
