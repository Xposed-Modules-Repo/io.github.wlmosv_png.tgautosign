# 构建

从源码到可安装 APK 的完整流程。**全部在手机本地完成，不需要 PC。**

## 前置

| 项 | 要求 |
|---|---|
| 环境 | Debian chroot（Termux / 类似方案均可），或任意 Linux |
| JDK | 17 及以上（`javac --release 17`） |
| Python | 3.8+ |
| 依赖 jar | `android.jar` / `libxposed-api-102.jar` / `d8.jar` / `apksigner.jar` |
| donor APK | 一个已签名的历史版本，用作资源底包 |

`env.sh` 里配置这些路径：

```sh
TGAS_BUILD_ROOT=/path/to/TGAutoSign-build
TGAS_WORK=/data/local/tmp/eta/tgbuild
TGAS_ANDROID_JAR=$TGAS_BUILD_ROOT/tools/libs/android.jar
TGAS_LIBXPOSED=$TGAS_BUILD_ROOT/tools/libs/libxposed-api-102.jar
TGAS_R8=$TGAS_BUILD_ROOT/tools/libs/android-16/lib/d8.jar
TGAS_APKSIGNER=$TGAS_BUILD_ROOT/tools/libs/android-16/lib/apksigner.jar
TGAS_DONOR=$TGAS_BUILD_ROOT/TGAutoSign-v1.7.8-178-release.apk
```

## 一条命令（含全部门禁）

```sh
cd <源码目录>
sh build.sh
```

它会依次跑：

1. 资源守卫（改了 `res/` 或 `AndroidManifest.xml` 就 FATAL，因为本机链不重编资源表）
2. `check-versions.py` —— 三处版本号一致 + CHANGELOG 不超前
3. `check-chlog-i18n.py` —— CHANGELOG 中英配对
4. `check-ui-i18n.py` —— 界面文案英文映射
5. `check-wiring.py` —— 接线自检
6. `check-orphan-prefix.py` —— 孤儿键前缀长度降序
7. README 日志段与 CHANGELOG 逐字节比对
8. 单测：SignLogic / HostSymbols / ReceiveChain / PendingState
9. javac + d8 → `$TGAS_WORK/dex/classes.dex`

**任何一道不过都会 FATAL，不出 dex。**

## 出包四段

`build.sh` 只出 dex。剩下三段必须分开跑，因为工具分布不同：

```sh
# ① 编译（linux）
sh build.sh

# ② donor 做底，换 dex / manifest / module.prop / scope.list（android，需要 unzip）
TGAS_DONOR=<donor.apk> sh scripts/2-stage-apk.sh

# ③ 字节级改 manifest 版本号（linux）
#    要求新版本名与 donor 的版本名字符数相同
python3 scripts/patch_axml_version.py \
    $TGAS_WORK/repack/AndroidManifest.xml 1.7.3 173

# ④ 打包 + 签名 + 验签（linux）
sh scripts/3-sign.sh

# ⑤ 条目合规校验（必须做）
python3 scripts/verify-apk.py $TGAS_WORK/out.signed.apk
```

## 为什么拆成四段

| 步骤 | 只能在 | 原因 |
|---|---|---|
| javac / d8 / 签名 | linux | JDK 与 Python 只在 Linux 侧 |
| 解压 donor APK | android | `unzip` 在 Linux 侧的时序不稳 |
| aapt2（改资源时才需要） | android | aapt2 是 Android 二进制，Linux 侧 Exec format error |

**dex 与 APK 通过 `/data/local/tmp` 交换**（两个环境共享同一物理目录）。

## 必须验证的两件事

### 1. 三处版本号一致

```sh
dumpsys package io.github.wlmosv_png.tgautosign | grep -E "versionName|versionCode"
unzip -p "$(pm path io.github.wlmosv_png.tgautosign | sed 's/package://')" \
    META-INF/xposed/module.prop | grep -E "^version"
```

显示位置不同、数据来源不同：

| 显示位置 | 来源 |
|---|---|
| 系统设置 / LSPosed 模块信息 | `AndroidManifest.xml`（donor 带来，必须单独 patch） |
| LSPosed Manager 列表 | `module.prop` |
| `/jmb` 面板内 | `UpdateChecker.VERSION_NAME` |

### 2. 条目合规（这一步最容易漏）

```sh
python3 scripts/verify-apk.py <apk>
```

期望输出：

```
✅ resources.arsc       STORED  offset=...  aligned
✅ classes.dex          STORED  offset=...  aligned
✅ AndroidManifest.xml  STORED  offset=...  aligned
✅ 满足 Android 11+ 安装要求
```

**为什么本机装成功不能证明用户装得上**：`pm install` 以 root 运行会绕过 Android 11+ 对 `resources.arsc` 的对齐校验。用户点安装才会触发，报 `INSTALL_FAILED_INVALID_APK` 或 -124 错误。

历史上踩过：出包脚本把 `classes.dex` 设成 STORED 却没做 4 字节对齐，本机 `Success`，用户全部装不上。

## 安装

```sh
# 先复制到 /data/local/tmp（pm install 读不了 /sdcard）
cp <apk> /data/local/tmp/eta/install.apk
chmod 644 /data/local/tmp/eta/install.apk
pm install -r /data/local/tmp/eta/install.apk
```

同版本号重装要加 `-d`：

```sh
pm install -r -d /data/local/tmp/eta/install.apk
```

## 版本号规则

**构建版本号 = 线上最新 Release + 1。**

| 文件 | 字段 |
|---|---|
| `app/build.gradle` | `versionCode` / `versionName` |
| `.../update/UpdateChecker.java` | `VERSION_CODE` / `VERSION_NAME` |
| `.../META-INF/xposed/module.prop` | `version=` / `versionCode=` |

**CHANGELOG 只在真正发版时写。** 改代码阶段写了会让 README 宣传一个还没发布的版本。`check-versions.py` 会拦。

**版本名必须 5 字符**（`1.7.3`），因为 `patch_axml_version.py` 做的是等长字节替换。`1.7.10` 这种用不了。

## 发版

发版要同时推两个仓库：

```sh
# ① 源码仓
git push origin master

# ② 两个仓都建 Release + 上传 APK + sha256sum.txt
#    详见 tools/release.py 或历史提交记录

# ③ 同步发布仓 README
git clone https://github.com/Xposed-Modules-Repo/io.github.wlmosv_png.tgautosign.git relrepo
cp README.md README.en.md relrepo/
# 改互链（源码仓 → 发布仓）
# 注意：CHANGELOG 链接保持指向源码仓（发布仓没有 CHANGELOG）
```

## 常见失败

| 症状 | 原因 |
|---|---|
| `javac: not found` | 跑在 android 环境了，换 linux |
| `unzip: not found` | 跑在 linux 环境了，换 android |
| aapt2 `Exec format error` | aapt2 是 Android 二进制，必须在 android 环境 |
| `entry "release" does not contain a key` | keystore 别名是 `wlmosv`，不是 `release` |
| 用户报「装不上」 | 跑 `verify-apk.py`，多半是 arsc 未对齐 |
| `INSTALL_FAILED_VERSION_DOWNGRADE` | 新包 versionCode 低于已装版本，加 `-d` 或提高版本号 |
| 装完版本号还是旧的 | 没 patch `AndroidManifest.xml` |
| 门禁报 README 日志段不一致 | 用 `gen-readme-changelog.py` 输出**整段替换**，不要手工拼 |
| 门禁报界面文案缺英文 | 新增的 `Lang.tr("中文…")` 没在 `Lang.java` 的 `EN.put` 补映射 |

## 注意

- **本机链不重编资源表**。只替换 `AndroidManifest.xml` 一个条目，`res/` 与 `resources.arsc` 保持 donor 原样。真要改 `res/` 得走 aapt2 链。
- 出包后 `pm install` 成功 ≠ 用户装得上。**必须跑 `verify-apk.py`。**
