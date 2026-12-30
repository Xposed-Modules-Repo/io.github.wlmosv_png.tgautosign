<div align="center">

<p align="center">
  <a href="https://github.com/wlmosv-png/TGAutoSign/releases/download/176-1.7.6/TGAutoSign-v11-showcase.mp4"><img src="https://raw.githubusercontent.com/wlmosv-png/TGAutoSign/master/docs/assets/showcase-v11-cover.jpg" alt="观看 60 秒功能演示 · 1080p / 60 帧 / 含音乐" width="100%"></a>
</p>

<p align="center"><a href="https://github.com/wlmosv-png/TGAutoSign/releases/download/176-1.7.6/TGAutoSign-v11-showcase.mp4">观看 60 秒功能演示 · 1080p / 60 帧 / 含音乐</a></p>

<!-- GitHub READMEs do not reliably embed external MP4 players. The poster links to the original release asset. -->

<p align="center"><b>中文</b> · <a href="https://github.com/Xposed-Modules-Repo/io.github.wlmosv_png.tgautosign/blob/main/README.en.md">English</a></p>

**点一次，签一年。**  ·  *Tap once. Signed every day.*

在 Telegram 里点一下它的签到按钮 —— 之后再也不用管。

回调按钮、文本指令、群签到都支持；签到窗口、断网补签、多账号隔离、限流退避内置。
管理面板就在 Telegram 内 —— 任意聊天发 `/jmb`。

[![Latest Release](https://img.shields.io/github/v/release/Xposed-Modules-Repo/io.github.wlmosv_png.tgautosign?label=%E6%9C%80%E6%96%B0%E7%89%88%E6%9C%AC&labelColor=16181d&color=2b7a5b)](https://github.com/Xposed-Modules-Repo/io.github.wlmosv_png.tgautosign/releases/latest)
[![Downloads](https://img.shields.io/github/downloads/Xposed-Modules-Repo/io.github.wlmosv_png.tgautosign/total?label=%E4%B8%8B%E8%BD%BD%E9%87%8F&labelColor=16181d&color=2b7a5b)](https://github.com/Xposed-Modules-Repo/io.github.wlmosv_png.tgautosign/releases)
[![API](https://img.shields.io/badge/libxposed-API%20102-2b7a5b?labelColor=16181d)](https://github.com/LSPosed/LSPlant)
[![License](https://img.shields.io/badge/license-GPLv3-2b7a5b?labelColor=16181d)](https://github.com/wlmosv-png/TGAutoSign/blob/master/LICENSE)
[![Telegram Group](https://img.shields.io/badge/Telegram-Join%20Group-2b7a5b?labelColor=16181d&logo=telegram&logoColor=white)](https://t.me/+V2Oyu8pSubs4ZjE0)

**[下载最新版 APK](https://github.com/Xposed-Modules-Repo/io.github.wlmosv_png.tgautosign/releases/latest)** · [源码仓库](https://github.com/wlmosv-png/TGAutoSign)

<sub>只从这两个地址下载。第三方站点的转载包请用下方指纹自行比对。</sub>

作者 **wlmosv** · 好用的话 [给源码仓库点个 Star](https://github.com/wlmosv-png/TGAutoSign)

<sub>[完整 FAQ](docs/FAQ.md) · [架构](docs/ARCHITECTURE.md) · [构建](docs/BUILDING.md) · [隐私](PRIVACY.md) · [安全](SECURITY.md) · [参与贡献](CONTRIBUTING.md)</sub>

</div>

---

### 本地运行 · Local by design

<sub>无需账号密码、不碰官方 API、数据全在设备上。</sub>

- **唯一联网行为**是每 12 小时一次的更新检查，可在设置中关闭，不携带任何签到数据
- 签到目标与已签状态存在 Telegram 进程的本地存储，**不离开设备**
- 模块**不申请**存储、通知、安装权限；自动化操作全部在设备侧完成，不经任何中转服务器


<details>
<summary><b>验证方式与签名指纹</b> · <i>Verify the build</i></summary>

<br>

官方 APK 签名证书 · *official signing certificate*

```
SHA-256  AF:55:24:CD:55:4A:E6:ED:E3:EC:27:47:C7:BE:D1:59
         B0:9B:C4:F6:A4:32:44:A6:8B:46:22:E9:46:32:25:C8
SHA-1    58:A2:B4:D3:F2:83:9A:92:7A:D4:0C:23:51:FE:43:AB:6F:D3:FB:C3
```

自己核对 · *check it yourself*

```sh
keytool -printcert -jarfile TGAutoSign-*.apk   # 比对上面的指纹
sha256sum TGAutoSign-*.apk                     # 比对 Release 里的 sha256sum.txt
```

全仓库只有 `update/UpdateChecker.java` 一个类发起网络连接，可直接审计。
指纹对应 2026-09 起使用的 release key；若将来更换密钥，会在 Release 说明中公告。

> ⚠️ **风险提示** · *Risk notice* — 任何 Telegram 自动化都存在账号被限制的可能。本模块采用客户端侧签到、随机时窗与退避策略，已尽可能平滑，但**不承诺零风险**。

</details>

---

## 界面一览 · Screenshots

真实模块截图由 `/jmb shots` 导出，目标名为占位文本；上方视频为功能动画示意。

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/wlmosv-png/TGAutoSign/master/docs/assets/overview-dark-v11.jpg">
    <img src="https://raw.githubusercontent.com/wlmosv-png/TGAutoSign/master/docs/assets/overview-light-v11.jpg" alt="TGAutoSign overview: main panel, targets, settings" width="100%">
  </picture>
</p>

<details>
<summary>展开原始截图 · 深色 / 浅色对照</summary>

### 管理面板

| Dark | Light |
| --- | --- |
| <img src="https://raw.githubusercontent.com/wlmosv-png/TGAutoSign/master/docs/assets/shot-main-dark.png" alt="管理面板 dark" width="360"> | <img src="https://raw.githubusercontent.com/wlmosv-png/TGAutoSign/master/docs/assets/shot-main-light.png" alt="管理面板 light" width="360"> |

### 签到目标

| Dark | Light |
| --- | --- |
| <img src="https://raw.githubusercontent.com/wlmosv-png/TGAutoSign/master/docs/assets/shot-targets-dark.png" alt="签到目标 dark" width="360"> | <img src="https://raw.githubusercontent.com/wlmosv-png/TGAutoSign/master/docs/assets/shot-targets-light.png" alt="签到目标 light" width="360"> |

### 设置

| Dark | Light |
| --- | --- |
| <img src="https://raw.githubusercontent.com/wlmosv-png/TGAutoSign/master/docs/assets/shot-settings-dark.png" alt="设置 dark" width="360"> | <img src="https://raw.githubusercontent.com/wlmosv-png/TGAutoSign/master/docs/assets/shot-settings-light.png" alt="设置 light" width="360"> |

</details>

## 它能做什么 · What it does

| 能力 · Capability | 说明 · Description |
| --- | --- |
| **点一次就学会** · **Tap once, it learns** | 在 bot 里点一下签到按钮，之后每天自动重放；按钮 data 变了也跟得上<br>*Tap the bot's button once and it replays daily — even when the callback data changes.* |
| **文本指令也行** · **Text commands too** | 填 bot ID + 指令（如 `/checkin`），到点自动发<br>*Set bot ID + command (e.g. `/checkin`); sent on schedule.* |
| **群 / 频道签到** · **Group & channel check-ins** | 群 ID 同样支持，回复判定按群内消息走<br>*Group IDs supported; replies are read from group messages.* |
| **时间你说了算** · **Your schedule** | 签到窗口 · 每目标随机时刻 · 错开间隔 · 补签截止 · 暂停一周<br>*Window · per-target random slots · spacing · make-up deadline · pause a week.* |
| **不硬刚风控** · **Rate-limit friendly** | 失败退避 5m→15m→45m→2h→4h · 尊重 `FLOOD_WAIT` · 断网自动补签<br>*Backoff on failure · waits out `FLOOD_WAIT` · catches up when back online.* |
| **不想签的挡得住** · **Block what you don't want** | 关键词 / 正则规则 · 整只 bot 排除 · 单个目标冻结<br>*Keyword / regex rules · block a whole bot · freeze a single target.* |
| **多账号互不干扰** · **Multi-account, isolated** | 目标与已签状态按账号隔离；可一键把目标复制到其它账号<br>*Targets and signed-state are per account; copy targets across accounts.* |
| **每天一条摘要** · **Daily summary** | 发到自己的收藏夹，不弹系统通知；连续失败 3 天额外告警<br>*One message to your Saved Messages; alert after 3 failing days.* |
| **中英双语界面** · **Bilingual UI** | 英文设备装上即英文；设置里可手动切换<br>*English out of the box on English devices; switchable in Settings.* |
| **数据全在本地** · **Local by design** | 仅更新检查联网，可关闭<br>*Only the update check goes online — and it can be turned off.* |

---

## 支持的客户端 · Supported clients

模块先按宿主包名判定，再按标志类能力兜底，命中才注入。

<sub>**要求**：已 root + LSPosed（libxposed **API 102** 及以上，见 LSPosed Manager → 设置 → 关于）。**不支持**：未 root 设备、Telegram X、独立服务器部署。</sub>
*Matched by host package first, then by flag classes as fallback — only injects on a match.*

| 客户端 · Client | 包名 · Package | 状态 · Status |
| --- | --- | --- |
| Telegram（Play / 默认渠道）| `org.telegram.messenger` | ✅ 13.1.1 实测 · **13.2.0 已适配** · *tested on 13.1.1; 13.2.0 adapted* |
| Telegram（官网直连版）| `org.telegram.messenger.web` | ✅ **13.4.0 实测** · 自动适配 · *tested on 13.4.0; auto-adapts* |
| Nagram（NextAlone）| `xyz.nextalone.nagram` | ✅ 12.10.3 实测 · *tested* |
| Nagram XF | `fork.risin42.nagramx` | ✅ 实测 · *tested* |
| ExteraLess | `com.exteraless.app` | ✅ 12.10.5 实测 · *tested* |
| Mercurygram | `it.belloworld.mercurygram` | ✅ 12.10.3.1 实测 · *tested* |
| Turrit | `org.telegram.group` | ✅ 1.9.0.4.2 实测 · *tested* |
| Nnngram（NextAlone）| `xyz.nextalone.nnngram` | ✅ 12.10.6 实测 · *tested* |
| AyuGram | `com.radolyn.ayugram` | ✅ 实测 · *tested* |
| Nagram / NagramX / NagramNX | `nu.gpu.nagram` 等 | ✅ 实测 · *tested* |
| 其它 Telegram-Android fork | 任意 | 标志类齐全即注入 · *injects if flags intact* |
| Telegram X | — | ❌ 不注入（换内核）· *not injected* |

**版本适配 · Version adaptation**：Telegram 每个大版本都会重排内部类名，同一版本的不同渠道（Play / 官网）混淆名也不相同。模块在运行时**自己解析宿主**（读取 APK 的 dex 按结构指纹定位），解析结果缓存到本地，下次启动免扫描 —— **Telegram 更新后无需等待模块发版**。解析失败时会明确报「宿主未适配」并只保留 `/jmb` 命令与按钮学习，绝不假装适配成功。原理见 [架构说明](docs/ARCHITECTURE.md)。
*Telegram reshuffles internal class names every major release — and different channels (Play / direct) of the same version use different names. The module **resolves the host itself at runtime** (parsing the APK's dex by structural fingerprint), caches the result locally, and skips rescanning next launch — **no module update needed after a Telegram update**. If resolution fails it explicitly reports "host not supported" and keeps only `/jmb` commands and button learning — it never fakes a successful adaptation. See [Architecture](docs/ARCHITECTURE.md).*
*Since Telegram **13.2.0**, R8 no longer keeps `org.telegram.messenger.*` class names. The module ships a host-symbol resolution layer: legacy clients still resolve by original names (13.1.1 and older, plus all non-obfuscated forks, behave exactly as before); new builds resolve by structural fingerprints and a version map, and every mapped class is structurally verified. If verification fails the module reports "host version not supported" and keeps only the `/jmb` commands and button learning — it never fakes a successful adaptation.*

> ⚠️ **作用域 · Scope**：LSPosed 里默认只勾了官方版。用第三方客户端，请把**对应客户端**也勾进模块作用域。
> *LSPosed enables only the official client by default. Using a third-party client? Tick **that** client in scope too.*

---

## 30 秒上手 · 30-second setup

| 步骤 · Step | 做什么 · Do this |
| --- | --- |
| **1** | 装 APK → LSPosed → **模块** 里启用 TGAutoSign<br>*Install the APK → LSPosed → **Modules** → enable TGAutoSign* |
| **2** | **作用域**里勾选你在用的 Telegram 客户端<br>*Tick your Telegram client in **Scope*** |
| **3** | 完全停掉 Telegram，再重新打开<br>*Fully stop Telegram, then reopen it* |
| **4** | 任意聊天发 `/jmb` → 到 bot 会话**点一次它的签到按钮**<br>*Send `/jmb` in any chat → tap the button once in the bot chat* |

> 完成。之后每天自动签，想看状态随时发 `/jmb`。
> *Done. It signs daily from then on — send `/jmb` anytime to check.*

---

## 常见问题 · FAQ

**Q：装完没反应，`/jmb` 也打不开**
LSPosed 里模块启用了吗？作用域勾了吗？**完全停止 Telegram** 再重开（不是返回桌面）。

**Q：签到没生效 / 状态一直「未确定」**
`/jmb → 自诊断` 看链路自检。锚点全绿说明模块正常，问题在 bot 回复内容。

**Q：显示「回复认不出，可补判定词」**
bot 回了但措辞不在词表里。`/jmb → 未识别回复` 看原文，然后到 `设置 → 回复判定词` 补一条。

**Q：设置了 12 点，为什么别的时刻也签了**
定时不是唯一触发源。打开 Telegram、网络恢复、进入窗口都会触发。只要当天没签，任一个都会让它签。

**[完整 FAQ →](docs/FAQ.md)** · [架构说明 →](docs/ARCHITECTURE.md) · [构建方法 →](docs/BUILDING.md) · [隐私说明 →](PRIVACY.md) · [安全报告 →](SECURITY.md) · [参与贡献 →](CONTRIBUTING.md)

---

## 更新日志 · Changelog

### v1.7.6 (176) — 2026-12-29

**新增功能**：新增批量群发文本 · 新增目标会话跳转 · 新增待确认冷却到期自动解除 · 新增自动重试的独立触发通道

**改进**：自动重试遵守目标固定时刻 · 用户主动打开 TG 不再被自动检查冷却拦截 · 固定时刻改为目标级判定 · 菜单与图标整理

**修复**：修复发送间隔约束在系统冻结恢复后失效 · 修复发送触发的账号归属错误 · 修复自动重试重复发送当日已签目标 · 修复自动解除后目标被重新标记为待确认 · 修复待确认置位时间缺失导致无法自动解除 · 修复删除目标后残留待确认时间戳键 · 修复批量群发长期停留在排队状态 · 修复槽位等待期间重复触发同一目标

**测试**：补充逻辑测试与源码守卫

### v1.7.5 (175) — 2026-12-15

**判定体系**：重构签到回复判定，将签到语境与成功证据分离 · 新增回复关联上下文透传，覆盖全部判定入口 · 新增可靠关联的语境放行裁定 · 新增动作完成类成功证据 · 明确受理与完成的边界，受理不判成功

**安全守卫**：保留并强化失败证据优先级 · 保留否定、公告、教程、帮助、面板过滤 · 强化持久化安全门控

**测试与验证**：新增触发语境绑定专项测试 · 完成真机运行验证

**Telegram 兼容性**：重构宿主内部符号识别机制，降低对固定包名结构的依赖 · 优化符号缓存机制，增加宿主构建指纹校验 · 改进符号解析失败后的自动重试与恢复机制 · 增加宿主结构解析超时控制，完善异常处理 · 优化兼容性诊断信息，便于定位宿主版本变化引起的问题

**多账号管理**：修复部分环境下账号数量统计异常的问题 · 统一真实账号槽位的识别与统计口径 · 改进非连续账号槽位的识别与处理 · 修正宿主账号数量异常上报导致的虚假账号条目问题

**签到目标与数据展示**：修复账号统计与签到目标数量不一致的问题 · 优化多账号场景下的数据统计一致性 · 完善账号识别及诊断信息

**稳定性与测试**：增加宿主兼容性回归检查 · 完善账号识别与候选匹配测试 · 增加异常场景下的安全处理检查 · 将相关检查纳入构建验证流程

[完整更新日志 →](https://github.com/wlmosv-png/TGAutoSign/blob/master/CHANGELOG.md)

## 许可 · License

基于 **GPLv3** 开源，仅供个人学习与自有账号使用。
请遵守 Telegram 服务条款及各群组 / 机器人规则。

*Licensed under **GPLv3**. For personal use with your own accounts.
Please respect Telegram's Terms of Service and each group's / bot's rules.*

---

<p align="center"><sub>Made by wlmosv · <a href="https://github.com/wlmosv-png/TGAutoSign">点个 Star 是持续更新的动力</a></sub></p>
