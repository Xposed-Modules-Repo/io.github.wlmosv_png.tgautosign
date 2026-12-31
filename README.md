<div align="center">

<p align="center">
  <a href="https://github.com/wlmosv-png/TGAutoSign/releases/download/176-1.7.6/TGAutoSign-v11-showcase.mp4"><img src="https://raw.githubusercontent.com/wlmosv-png/TGAutoSign/master/docs/assets/showcase-v11-cover.jpg" alt="观看 60 秒功能演示 · 1080p / 60 帧 / 含音乐" width="100%"></a>
</p>

<p align="center"><a href="https://github.com/wlmosv-png/TGAutoSign/releases/download/176-1.7.6/TGAutoSign-v11-showcase.mp4">观看 60 秒功能演示 · 1080p / 60 帧 / 含音乐</a></p>

</div>

<div align="center">

<h1>TGAutoSign</h1>
<p><b>中文</b> · <a href="https://github.com/Xposed-Modules-Repo/io.github.wlmosv_png.tgautosign/blob/main/README.en.md">English</a></p>
<h3>点一次，之后交给它。</h3>
<p>按钮学习 · 灵活定时 · 回复确认 · 多账号隔离</p>
<p><a href="https://github.com/Xposed-Modules-Repo/io.github.wlmosv_png.tgautosign/releases/latest"><img src="https://img.shields.io/github/v/release/Xposed-Modules-Repo/io.github.wlmosv_png.tgautosign?label=%E7%89%88%E6%9C%AC&labelColor=18232d&color=3b877e&style=flat" alt="Release"></a>
<a href="https://github.com/Xposed-Modules-Repo/io.github.wlmosv_png.tgautosign/releases"><img src="https://img.shields.io/github/downloads/Xposed-Modules-Repo/io.github.wlmosv_png.tgautosign/total?label=%E4%B8%8B%E8%BD%BD%E9%87%8F&labelColor=18232d&color=3b877e&style=flat" alt="Downloads"></a>
<a href="https://github.com/wlmosv-png/TGAutoSign/stargazers"><img src="https://img.shields.io/github/stars/wlmosv-png/TGAutoSign?label=Stars&labelColor=18232d&color=3b877e&style=flat" alt="Stars"></a>
<a href="https://github.com/libxposed/api"><img src="https://img.shields.io/badge/libxposed-API%20102%2B?label=libxposed&labelColor=18232d&color=3b877e&style=flat" alt="API"></a>
<a href="https://github.com/wlmosv-png/TGAutoSign/blob/master/LICENSE"><img src="https://img.shields.io/badge/license-GPLv3?label=license&labelColor=18232d&color=3b877e&style=flat" alt="License"></a>
<a href="https://t.me/+V2Oyu8pSubs4ZjE0"><img src="https://img.shields.io/badge/Telegram-%E4%BA%A4%E6%B5%81%E7%BE%A4?logo=telegram&labelColor=18232d&color=3b877e&style=flat" alt="Community"></a></p>
<p><a href="https://github.com/Xposed-Modules-Repo/io.github.wlmosv_png.tgautosign/releases/latest"><b>下载正式版</b></a> &nbsp; · &nbsp; <a href="https://github.com/wlmosv-png/TGAutoSign/blob/master/CHANGELOG.md"><b>更新日志</b></a> &nbsp; · &nbsp; <a href="https://github.com/wlmosv-png/TGAutoSign/blob/master/docs/FAQ.md"><b>FAQ</b></a> &nbsp; · &nbsp; <a href="https://github.com/wlmosv-png/TGAutoSign"><b>源码与反馈</b></a></p>
<p>管理面板就在 Telegram 内，发送 <code>/jmb</code> 即可打开。</p>
<sub>by wlmosv · Android 8.0+ · Root · libxposed API 102+</sub>

</div>

---

## 先用起来

1. 安装正式 APK，在框架中启用模块，**作用域勾选实际使用的 Telegram 客户端**。
2. 完全停止并重新打开 Telegram，发送 `/jmb` 打开管理面板。
3. 手动签到一次：按学习与确认设置，捕捉到的候选会进入**待添加**，由你选择匹配按钮并确认；符合规则或设置时，也可直接加入。网页、小游戏链接不等于回调签到按钮。
4. 检查目标列表，配置账号的签到窗口或单目标固定时刻，并开启需要的自动化选项。**加入目标不等于已经自动签成功。**

## 它能做什么

| 能力 | 当前行为 |
| --- | --- |
| 按钮学习 | 从一次手动签到捕捉候选，按设置确认或直接加入；跟踪最新 Bot 面板，不盲点过期按钮数据。 |
| 多种签到方式 | 回调按钮、文本指令、群／频道目标；骰子、飞镖、保龄球、足球、老虎机、篮球六种媒体表情。 |
| 两级定时 | 账号级窗口、目标时刻与错开间隔；也可单独指定目标固定时刻。自动重试同样遵守固定时刻，一个未到点目标不会拖住其它符合条件的目标。 |
| 依据回复确认 | 发出不等于成功。结合可靠回复关联与有效完成证据判断；“收到／正在处理”仍待确认，失败与非结果内容继续受守卫约束。 |
| 补签与重试 | 网络恢复、已开启的上线检查可触发符合条件的任务；待确认目标满 20 分钟后可重新尝试，仍受发送／重试上限、退避等约束，已签目标跳过。 |
| 有序发送 | 实际发送认领槽位，相邻至少间隔 1.5 秒；进程冻结恢复后也不集中齐发。这是最小间隔，不是吞吐承诺，仍需遵守服务端限流。 |
| 多账号隔离 | 目标、设置、已签状态按账号隔离；可复制目标到其它账号，不把当天成功记录一起复制。 |
| 目标可控 | 关键词／正则、整 Bot 排除、单目标冻结／暂停、手动重试与状态纠正；列表可直接打开目标会话。 |
| 批量文本 | 为当前账号已配置目标排队发送相同文本，支持取消与结算；不是遍历所有群或联系人广播。 |
| 日常可见 | 收藏夹摘要、日历与统计、开屏状态、可选签到音效；运行日志、规则测试器和自诊断辅助排查。 |
| 外观与数据 | 8 套配色、深浅模式、中英界面、配置导出／导入与自动备份。跨客户端状态交换需配套 Root 侧合并机制，不是内置云同步。 |

## 1.7.6 这次更新了什么

- 新增批量群发文本、目标会话直达。
- 待确认冷却到期可解除，并通过独立通道自动重试，保留次数与退避约束。
- 固定时刻改为目标级判断，修复账号归属、重复排队及冻结恢复后发送扎堆等问题。
- 此前 1.7.5 已重构回复语境与完成证据识别；并不意味着所有 Bot 的回复都能无条件识别。

[查看正式发布说明](https://github.com/wlmosv-png/TGAutoSign/releases/tag/176-1.7.6) · [查看全部版本历史](https://github.com/wlmosv-png/TGAutoSign/blob/master/CHANGELOG.md)

## 界面一览 · Screenshots

保留的模块实机界面示例由 `/jmb shots` 导出，目标名为占位文本；截图并非本轮对当前版本重新采集，菜单细节可能已有变化。上方视频为功能动画示意。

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

## 兼容性与边界

<details>
<summary>兼容性详情与支持边界</summary>


**正式版验证依据：**1.7.6 更新日志记录 **Telegram 13.4.6（74211）**。此前版本记录过 13.3.1／13.4.0 与若干第三方客户端；历史测试不代表每个客户端当前最新版都已重新验证。

| 客户端 | 作用域与适用条件 |
| --- | --- |
| 官方 Telegram | `org.telegram.messenger`、`org.telegram.messenger.web`；勾选实际安装包对应作用域。 |
| 有历史实测的第三方客户端 | Nagram、Nagram XF、ExteraLess、Mercurygram、Turrit、Nnngram、AyuGram、NagramNX 等；以具体构建的宿主结构为准。 |
| 其它 Android fork | 宿主结构兼容时可能可用，不承诺全部支持。 |
| Telegram X／无 Root／独立服务器部署 | 不支持。 |

宿主更新后可通过后台结构解析与本地缓存减少对版本映射表的依赖，**不等于承诺适配所有未来版本**。失败时查看自诊断中的未适配提示，并带日志反馈。原理见[架构说明](https://github.com/wlmosv-png/TGAutoSign/blob/master/docs/ARCHITECTURE.md)。

</details>

## 隐私、联网与备份

<details>
<summary>隐私、联网与备份说明</summary>

- 不要求单独提交验证码、账号密码或 Telegram API 凭据。模块通过宿主执行操作，并继承宿主进程的能力；不能宣传成“技术上无法接触消息”。
- 签到配置与状态本地保存。Telegram 签到操作仍经 Telegram 联网；更新检查可关闭，下载更新也会连接发布资源地址。
- **可选外部通知**支持 ntfy／Bark／Webhook，配置并使用后会把通知文本发送至指定地址，因此不能笼统声称“唯一联网只有更新检查”。
- 导出、备份、Root 侧同步文件和日志可能含目标信息或回复片段；分享前检查，清除 Telegram 数据或卸载前先备份。
- 遵守 Telegram 与 Bot／群组规则，**不承诺零风控**；后台执行也受宿主进程与系统省电策略影响。

[隐私详情](https://github.com/wlmosv-png/TGAutoSign/blob/master/PRIVACY.md) · [安全与正式签名指纹](https://github.com/wlmosv-png/TGAutoSign/blob/master/SECURITY.md)

</details>

## 常见问题

<details>
<summary>排错与常见问题</summary>

**发 `/jmb` 没反应？** 检查框架支持、模块启用状态和实际客户端的作用域，完全停止 Telegram 后重开。

**点了按钮却没出现在目标列表？** 先查待添加，再检查学习开关、匹配规则与排除设置；候选可能需要你确认。

**自检全绿却没结论？** 锚点正常不等于账号归属、发送和回复都正常。结合目标状态、本轮证据、日志与未识别回复排查，不要只往词表里加泛词。

**设了时间为什么别的时刻也执行？** 先分清账号级窗口与单目标固定时刻。打开 Telegram、恢复网络、自动重试是触发源，不是绕过目标约束的通行证；手动操作与自动重试也不是一回事。

**关定时是不是就完全不签了？** 不是，上线检查／网络恢复等仍可能触发。需要停止时，暂停／冻结或停用相关目标、账号，并检查其它自动触发设置。

**装两个客户端就能同步吗？** 不能据此认定同步已配置。跨端交换依赖配套 Root 侧文件合并；配置导出／导入是另一条迁移途径。

[完整 FAQ](https://github.com/wlmosv-png/TGAutoSign/blob/master/docs/FAQ.md) · [构建方法](https://github.com/wlmosv-png/TGAutoSign/blob/master/docs/BUILDING.md) · [参与贡献](https://github.com/wlmosv-png/TGAutoSign/blob/master/CONTRIBUTING.md)

</details>

## 下载与校验

使用[正式发布仓](https://github.com/Xposed-Modules-Repo/io.github.wlmosv_png.tgautosign/releases/latest)或[源码仓 Release](https://github.com/wlmosv-png/TGAutoSign/releases)。将 APK 哈希与对应 Release 的 `sha256sum.txt` 比对，将签名证书与 [SECURITY.md](https://github.com/wlmosv-png/TGAutoSign/blob/master/SECURITY.md) 比对；**APK 文件哈希与签名证书指纹不是同一个值**。

```sh
sha256sum TGAutoSign-*.apk
apksigner verify --print-certs TGAutoSign-*.apk
```

<details>
<summary>已发布版本历史 · 展开详情</summary>

## 更新日志 · Changelog

### v1.7.7 (177) — 2026-12-31

**新增功能**：TGA 命令停靠条（Canvas 胶囊，全新重绘） · /jmb 终端风拦截动画 · 项目发现卡片与三项目主题对话框 · 日志模型 v2：通道分离 + 事件码 + 统一查询 · 停靠条开关归入外观分区 · 推荐项目原始图标

**改进**：日志降噪与配额治理 · 界面与渲染性能 · 设置说明逐项对齐真实行为 · 文档与首页刷新

**修复**：/jmb 拦截前移到本地消息创建之前 · 不再吞掉新的 /jmb · 停靠条挂载方式修正 · /jmb 拦截不再弹发送错误气泡 · 待确认扫描尊重「忽略今日」 · fork 宿主映射按精确版本分档 · 账号状态隔离，导入与批量恢复安全 · 停止陈旧批量工作并校验缓存账号规则 · 日志页结果与稳定性 · 自动恢复限定到期目标 · 提醒证据、进度、服务端等待与跨天状态隔离 · 陈旧回调围栏与队列归属隔离 · 待确认重试加证据门槛 · 群聊禁止引用不匹配降级 · 多目标只记关联目标 · 去重键带账号前缀 · 多候选消歧两条链统一 · 命中词作用域收窄

**测试**：回归单测扩充 · 门禁与装机验证

### v1.7.6 (176) — 2026-12-29

**新增功能**：新增批量群发文本 · 新增目标会话跳转 · 新增待确认冷却到期自动解除 · 新增自动重试的独立触发通道

**改进**：自动重试遵守目标固定时刻 · 用户主动打开 TG 不再被自动检查冷却拦截 · 固定时刻改为目标级判定 · 菜单与图标整理

**修复**：修复发送间隔约束在系统冻结恢复后失效 · 修复发送触发的账号归属错误 · 修复自动重试重复发送当日已签目标 · 修复自动解除后目标被重新标记为待确认 · 修复待确认置位时间缺失导致无法自动解除 · 修复删除目标后残留待确认时间戳键 · 修复批量群发长期停留在排队状态 · 修复槽位等待期间重复触发同一目标

**测试**：补充逻辑测试与源码守卫

[完整更新日志 →](https://github.com/wlmosv-png/TGAutoSign/blob/master/CHANGELOG.md)

</details>

## 许可

GPLv3，仅供个人学习与自有账号使用。请遵守 Telegram 服务条款及各群组／机器人的规则。

作者 **wlmosv** · [源码／反馈](https://github.com/wlmosv-png/TGAutoSign) · [交流群](https://t.me/+V2Oyu8pSubs4ZjE0)
