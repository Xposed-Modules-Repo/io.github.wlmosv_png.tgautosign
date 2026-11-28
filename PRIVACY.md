# 隐私说明

本文件说明 TGAutoSign 会接触哪些数据、用来做什么、存在哪里。

**一句话：模块运行在 Telegram 进程内，技术上能读到你所有的聊天消息；但它只比对「你已发出的签到目标」的回复，不记录、不上传任何聊天内容。**

## 为什么需要这个文件

TGAutoSign 是一个 LSPosed 模块，它运行在 Telegram 自己的进程里。这种工作方式意味着它**具备**读取消息的能力 —— 这一点无法回避，也不该含糊。

下面把「能做什么」和「实际做什么」分开写清楚。

## 模块能接触到什么

| 数据 | 为什么接触 | 是否落盘 |
|---|---|---|
| **聊天消息文本** | 判定 bot 是否回了「签到成功 / 已签到 / 失败」等结论 | **否**，仅在内存中比对 |
| **会话 ID（dialogId）** | 确认这条回复来自你在等的那个 bot | 是，作为目标标识 |
| **bot 的 access_hash** | 跨账号复制目标时构造 InputPeer | 是，随目标条目保存 |
| **账号槽位索引** | 多账号隔离，避免 A 账号的目标判到 B 账号 | 是 |
| **Telegram 版本号 / 包名** | 适配混淆类名 | 是，用于缓存宿主符号解析结果 |

## 模块不会做什么

- ❌ **不上传任何聊天内容**。没有「把消息发到服务器」的代码路径。
- ❌ **不记录聊天历史**。消息文本只在判定函数内做一次字符串匹配，函数返回后即丢弃。
- ❌ **不读取非目标会话**。收到消息时先检查该会话是否在「已发出、等结论」的集合里，不在就立即返回。
- ❌ **不收集设备标识、IMEI、位置、通讯录**。
- ❌ **不申请** `INTERNET` 以外的敏感权限（模块本身只有一个联网用途，见下）。

## 唯一联网行为

每 12 小时一次，向 GitHub Releases API 查询是否有新版本。

- 可在 `设置 → 检查更新` 中关闭。
- 请求**不携带**任何签到数据、聊天内容、账号信息。
- 请求头里的 User-Agent 只包含模块版本号与作者标识（`TGAutoSign/1.7.3 (LSPosed module; wlmosv)`）。

## 数据存在哪

全部写入 Telegram 进程自己的私有目录：

```
/data/data/org.telegram.messenger/shared_prefs/tg_autosign_gen.xml
```

- 该文件位于**应用私有目录**，其他应用无法读取（需要 root 才能访问）。
- 卸载 Telegram 或清除其数据，该文件一并消失。
- 模块**没有**独立的应用数据目录。

## 数据长什么样

只保存签到所需的最小状态：

| 键 | 内容 | 例子 |
|---|---|---|
| `acc0_did_<id>` | 目标的会话 ID | `-1001234567890` |
| `acc0_last_<id>` | 该目标最近一次签到成功的日期 | `2026-11-29` |
| `acc0_retry_<id>` | 今天已重试次数 | `2` |
| `acc0_learned_<id>` | 学到的按钮 data 或指令文本 | `/checkin` |
| `hostsym_<包名>_<版本号>` | 宿主符号解析缓存 | `MessagesController=org.telegram.messenger.tp` |

**不含**任何消息正文、用户名、手机号、头像。

## 日志导出

`/jmb → 运行日志 → 导出` 会生成一个 txt 文件到 `Download/` 目录。

- 日志里会记录判定命中的**关键词**（如「签到成功」）与**截断后的原文片段**（默认前 60 字）。
- 用于排查「为什么这条回复判不出」。
- **导出前请自行检查是否含敏感信息**，再决定是否发给作者。
- 日志不会自动上传。

## 权限

模块自身 APK 只声明极少的权限（无存储、无位置、无通讯录）。它之所以能工作，是因为 LSPosed 把它注入到了 Telegram 进程里 —— 它用的是 **Telegram 的权限**，不是自己的。

这也是为什么本文件需要把边界写清楚：技术上它继承了 Telegram 的全部能力，实际只用其中很小一部分。

## 变更

本说明如有实质性变更，会在 CHANGELOG 中标注 `privacy` 标签。

---

**English summary**: TGAutoSign runs inside the Telegram process via LSPosed, so it *can* read your messages. It only compares replies from bots you explicitly configured for check-in, keeps only the minimal state needed (dialog IDs, dates, retry counters) in Telegram's private storage, and never uploads message content. The only network call is a 12-hourly GitHub release check, which can be disabled and carries no check-in data.
