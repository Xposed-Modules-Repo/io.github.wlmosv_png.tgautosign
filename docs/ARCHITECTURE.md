# 架构

本文说明 TGAutoSign 的工程结构与关键设计取舍。面向想改代码或想理解「它为什么这么写」的人。

## 整体形态

TGAutoSign 是一个 **LSPosed 模块**，不是一个独立应用。它没有自己的 Activity、没有自己的进程，而是被注入到 Telegram 的进程里，跟 Telegram 共享内存空间。

```
Telegram 进程
├── Telegram 自身代码
└── TGAutoSign（注入）
    ├── TGAutoSignEntry   注入入口，挂 Hook
    ├── TGAutoSignCore    业务主体（约 27k 行）
    ├── SignLogic         纯判定逻辑（无 Android 依赖，可单测）
    ├── SignStateStore    状态读写
    ├── HostSymbols       宿主符号解析（混淆适配）
    └── host/             dex 结构指纹定位
```

## 分层

```
Entry            注入点：Application.attach、MessagesController、NotificationCenter、LaunchActivity
   ↓
Core             业务：目标管理、调度、发送、判定分发、界面渲染
   ↓
SignLogic        纯逻辑：判定、闸门、状态机决策（可纯 JVM 单测）
SignStateStore   状态：last_ / opt_ / retry_ / pendcfm_ 等键的唯一入口
PrefsStore       持久化：统一 commit/apply 策略
   ↓
HostSymbols      宿主适配：把「旧类名」翻译成当前版本的真实类名
   ↓
host/HostLocator 结构指纹：解析宿主 dex，按方法签名/常量定位
```

**依赖方向自上而下。** `SignLogic` 不依赖 Android，所以判定规则可以被完整单测覆盖 —— 这是这个项目最重要的结构决策。

## 为什么判定要抽成纯函数

判定逻辑曾经散在 Core 里，依赖 Android Context，**纯 JVM 测试根本跑不起来**。后果是：

- 判定规则只能靠真机验证，一次回归要装包、等、看日志
- 同一个判定在三条链路上各写一遍，口径逐渐漂移
- 2026-10 出现过「单测绿、线上红」：阶段表判 SIGNED，生产链判 UNKNOWN

现在所有判定规则进 `SignLogic`，三条链路（长消息链 / 锚点 B / 发送回执）都调同一份。`SignLogicTest` 有 200+ 断言。

### 一个具体的坑：`matched` vs `matchedStrongest`

```java
matched(lower, words)          // 按词表顺序返回第一个命中
matchedStrongest(lower, words) // 按「非文档句 > 有结果形态 > 非泛词 > 更长 > 表序」取最强
```

用户词表里「成功」排在「签到成功」之前时，`matched` 会先命中泛词「成功」，再被成功形态判据拒绝，整条判不出。

**新代码一律用 `matchedStrongest`。** 生产链曾漏改这一处，导致单测通过但线上失效。

## 宿主符号解析（最难的一块）

### 问题

Telegram 13.2.0 起，官方 proguard 规则删掉了 `-keep class org.telegram.messenger.* { *; }`。从此：

- 类名被 R8 重写（`MessagesController` → `tp` / `vp` / `lp` …）
- **每个版本重排一次**
- **同一版本的不同渠道（Play / 官网）混淆名也不同**

13.3.1 实测：Play 版 `tp/vs/c1/y10/...`，官网版 `pp/ss/e1/a20/...` —— versionCode 只差 8，9 个名字没有一个相同。

13.4.0 起变化更深一层：R8 把整个 `org.telegram.messenger` 包的类**搬进了默认包**
（`MessagesController` → `e47`、`UserConfig` → `gyb`、`BaseController` → `tb0`）。
因此候选池不能只收带包名前缀的类，否则两万类里只剩个位数候选，结构自愈会整体失效。

### 三级解析

```
① 原名直查          Class.forName("org.telegram.messenger.MessagesController")
   ↓ 失败（= 混淆宿主）
② 运行时结构自愈    解析宿主 APK 的 dex，按结构指纹定位
   ↓ 结果落盘，下次启动免扫描
③ 版本映射表        按「包名 + 档位」查表（自愈不可用时的兜底）
```

**自愈是主路径，映射表是兜底。** 早期实现顺序反了 —— 映射表优先，而映射表按 versionCode 分档，跨渠道必然失配，且失配时会「拿到存在的错类」（弱契约放行），比直接失败更难查。

### 结构指纹怎么定

| 符号 | 判据 |
|---|---|
| `MessagesController` | 全包唯一 `(ArrayList,ArrayList,ArrayList,boolean,int)->boolean` |
| `NotificationCenter` | `(int,Object[])->void` 且体内调用 `SparseArray.keyAt` |
| `BaseController` | `MessagesController` 的父类 |
| `UserConfig` | `BaseController` 子类 + 引用字符串 `userconfing` |
| `SharedConfig` | 父类为 `Object` + 引用字符串 `mainconfig` + 字段数 ≥ 50 |
| `MessagesStorage` | `BaseController` 子类 + 引用字符串 `cache4.db` |
| `DialogObject` | 同时有 `static (Peer)->long` 与 `static (InputPeer)->long` |
| `SendMessagesHelper` | `BaseController` 子类 + `static (int)->自身` + ≥10 参方法 |
| `UserNameResolver` | 唯一 new `TL_contacts_resolveUsername` 的类 |

判据与 `tools/hostmap-gen.py` 同源，改一处要改两处。

### 缓存

```
hostsym_<包名>_<versionCode> = "MessagesController=...\nNotificationCenter=...\n..."
```

存在 Telegram 私有 prefs。版本号变了自然失效，不需要额外逻辑。

## 线程模型

| 线程 | 做什么 | 禁止 |
|---|---|---|
| 主线程 | Hook 回调、UI 渲染、状态机轻量读写 | **任何耗时操作** |
| 后台扫描线程 | dex 解析（`TGAutoSign-scan`） | 不碰 UI |
| mainHandler.postDelayed | 延迟任务、调度 | 回调里不做重活 |

**`Application.attach` 在主线程。** 在那里做 dex 解析（22k 类，数百毫秒）会直接把 Telegram 卡到 ANR，表现为「应用打不开」。这条踩过。

主线程拿不到符号就返回 null 走映射表，**绝不等待**；后台扫完清缓存并落盘。

## 状态层

### 键命名

```
acc<N>_<前缀><目标id>
```

前缀表在 `Keys.java`。有两份：

- `ENTRY_HEADS` —— 删目标时要清哪些键
- `ORPHAN_HEADS` —— 启动时扫哪些「孤儿键」

**`ORPHAN_HEADS` 必须按长度降序排列。** 清理用的是「首个前缀命中即 break」，短前缀排在前面会把复合键吃掉（`pendcfm_` 吃掉 `pendcfm_day_`），算出假 id 后当孤儿删掉 —— 跨天判据当场失效。有门禁 `check-orphan-prefix.py` 锁这条。

### 按天有效

大部分状态键带日戳（`last_` 存日期字符串、`retry_day_` 等），跨天自动失效。**新增按天状态时，必须同时实现读侧校验**，否则会变成「写了没人读」——`retry_day_` 曾经就是这样，导致重试计数永不归零。

### 轮次隔离

同一天内重试会推进轮次（`round_`）。判定结果带 `result_round_`，读取时比对当前轮次，不符即视为「本轮还没有结论」。目的是让上一轮的结论不污染新一轮。

## 发送链

```
sendSign
  ├── 闸门（SignLogic.decideSign）—— 已签 / 在途 / 熔断 / 账号停用 / 待确认 …
  ├── 解析 peer（bot → InputPeer，群 → InputPeerChannel）
  ├── 发送
  │   ├── 回调按钮 → TL_messages_getBotCallbackAnswer
  │   └── 文本指令 → TL_messages_sendMessage
  └── 等结论 → 三条链路任一命中即可
```

**闸门收敛到一处。** 历史上闸门散在 4 个地方（节流 / pendingSigns / kLast / 排队时间戳），彼此不知道对方存在，导致同一 bot 连发两条。

## 接收链

三条独立链路，任一命中即产生结论：

| 链路 | 来源 | 覆盖 |
|---|---|---|
| 长消息链 | `MessagesController.processUpdateArray` | 群消息、大部分私聊 |
| 锚点 B | `NotificationCenter.didReceiveNewMessages` | 私聊、编辑消息 |
| 发送回执 | `ConnectionsManager.sendRequest` 回调 | 回调按钮的 answer |

三条最终都调 `judgeReplyByPeer`，判定只有一份。

**链路健康标记（`chain_ok`）必须由三条链路都写。** 曾经只有锚点 B 写，导致重启后首次判定走长消息链时，界面误报「观察链路不健康」。

## 构建链

```
1    linux    build.sh                 六道门禁 + javac + d8 → classes.dex
2    android  2-stage-apk.sh           donor APK 做底，换 dex / manifest / module.prop / scope.list
2.5  linux    patch_axml_version.py    字节级改 manifest 版本号
3    linux    3-sign.sh                打包（STORED + 4 字节对齐）+ 签名 + 验签
4    linux    verify-apk.py            条目合规校验
```

**第 4 步不能省。** `pm install` 以 root 运行会绕过 Android 11+ 的 `resources.arsc` 对齐检查，本机装成功不代表用户装得上。

## 设计取舍

### 为什么不用 Kotlin / 协程

模块通过替换 dex 出包，构建链极简（javac + d8，无 Gradle 运行时）。引入 Kotlin 会带来 stdlib 依赖与编译链复杂度，收益不足以抵消。

### 为什么不用 Room / OkHttp

模块本体保持**零第三方运行时依赖**。JSON 用 Android 内置 `org.json`，HTTP 用 `HttpURLConnection`。这既减小体积，也减少供应链风险。

### 为什么界面是自绘 View 而不是 Compose

界面在 Telegram 进程内渲染，宿主已有 Compose 版本未知，且模块不能引入自己的 Compose 运行时。用原生 `LinearLayout` + 自绘 `Drawable` 是唯一稳妥选择。

### 为什么映射表还留着

自愈依赖读取宿主 APK。极少数客户端把 APK 放在不可读位置时，自愈不可用 —— 此时映射表是唯一出路。它会明确报「宿主未适配」，不会假装成功。
