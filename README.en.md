<div align="center">

<p align="center">
  <a href="https://github.com/wlmosv-png/TGAutoSign/releases/download/176-1.7.6/TGAutoSign-v11-showcase.mp4"><img src="https://raw.githubusercontent.com/wlmosv-png/TGAutoSign/master/docs/assets/showcase-v11-cover.jpg" alt="Watch the 60-second showcase · 1080p / 60 FPS / sound" width="100%"></a>
</p>

<p align="center"><a href="https://github.com/wlmosv-png/TGAutoSign/releases/download/176-1.7.6/TGAutoSign-v11-showcase.mp4">Watch the 60-second showcase · 1080p / 60 FPS / sound</a></p>

<!-- GitHub READMEs do not reliably embed external MP4 players. The poster links to the original release asset. -->

<p align="center"><a href="https://github.com/Xposed-Modules-Repo/io.github.wlmosv_png.tgautosign/blob/main/README.md">中文</a> · <b>English</b></p>

**Tap once. Signed every day.**

Tap the bot's check-in button in Telegram once — then never think about it again.
The control panel lives inside Telegram: send `/jmb` in any chat.

[![Latest Release](https://img.shields.io/github/v/release/Xposed-Modules-Repo/io.github.wlmosv_png.tgautosign?label=release&color=2b7a5b)](https://github.com/Xposed-Modules-Repo/io.github.wlmosv_png.tgautosign/releases/latest)
[![Downloads](https://img.shields.io/github/downloads/Xposed-Modules-Repo/io.github.wlmosv_png.tgautosign/total?label=downloads&color=2b7a5b)](https://github.com/Xposed-Modules-Repo/io.github.wlmosv_png.tgautosign/releases/latest)
[![API](https://img.shields.io/badge/libxposed-API%20102-2b7a5b?labelColor=16181d)](https://github.com/LSPosed/LSPlant)
[![License](https://img.shields.io/badge/license-GPLv3-2b7a5b?labelColor=16181d)](https://github.com/wlmosv-png/TGAutoSign/blob/master/LICENSE)
[![Telegram Group](https://img.shields.io/badge/Telegram-Join%20Group-2b7a5b?labelColor=16181d&logo=telegram&logoColor=white)](https://t.me/+V2Oyu8pSubs4ZjE0)

**[Download the latest APK](https://github.com/Xposed-Modules-Repo/io.github.wlmosv_png.tgautosign/releases/latest)** · [Source repo](https://github.com/wlmosv-png/TGAutoSign)

<sub>Download only from these two sources. For repacked builds elsewhere, compare the fingerprint below.</sub> · [Changelog](https://github.com/wlmosv-png/TGAutoSign/blob/master/CHANGELOG.md)

by **wlmosv** · if it's useful, [star the source repo](https://github.com/wlmosv-png/TGAutoSign)

<sub>[Full FAQ](docs/FAQ.md) · [Architecture](docs/ARCHITECTURE.md) · [Building](docs/BUILDING.md) · [Privacy](PRIVACY.md) · [Security](SECURITY.md) · [Contributing](CONTRIBUTING.md)</sub>

</div>

---

### Local by design

<sub>No account credentials, no official API, no data leaving your device.</sub>

- The **only outbound call** is an update check every 12 hours — it can be disabled, and it carries no sign-in data
- Targets and signed-state live in Telegram's local storage; they **never leave the device**
- The module requests **no** storage, notification or install permissions; all automation happens on-device, with no relay server


<details>
<summary><b>Verify the build</b></summary>

<br>

Official signing certificate

```
SHA-256  AF:55:24:CD:55:4A:E6:ED:E3:EC:27:47:C7:BE:D1:59
         B0:9B:C4:F6:A4:32:44:A6:8B:46:22:E9:46:32:25:C8
SHA-1    58:A2:B4:D3:F2:83:9A:92:7A:D4:0C:23:51:FE:43:AB:6F:D3:FB:C3
```

Check it yourself

```sh
keytool -printcert -jarfile TGAutoSign-*.apk   # compare against the fingerprint above
sha256sum TGAutoSign-*.apk                     # compare against sha256sum.txt in the release
```

Exactly one class opens a connection — `update/UpdateChecker.java` — so you can audit it.
The fingerprint corresponds to the release key in use since September 2026; any key rotation will be announced in the release notes.

> ⚠️ **Risk notice** — any Telegram automation carries some risk of account restriction. This module uses client-side check-ins, randomised slots and backoff, and is deliberately gentle, but **makes no zero-risk claim**.

</details>

---

## Screenshots

Real module screenshots, exported with `/jmb shots`; placeholder target names. The video above is an animated illustration.

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/wlmosv-png/TGAutoSign/master/docs/assets/overview-dark-v11.jpg">
    <img src="https://raw.githubusercontent.com/wlmosv-png/TGAutoSign/master/docs/assets/overview-light-v11.jpg" alt="TGAutoSign overview: main panel, targets, settings" width="100%">
  </picture>
</p>

<details>
<summary>Expand original screenshots · dark / light</summary>

### Main panel

| Dark | Light |
| --- | --- |
| <img src="https://raw.githubusercontent.com/wlmosv-png/TGAutoSign/master/docs/assets/shot-main-dark.png" alt="Main panel dark" width="360"> | <img src="https://raw.githubusercontent.com/wlmosv-png/TGAutoSign/master/docs/assets/shot-main-light.png" alt="Main panel light" width="360"> |

### Targets

| Dark | Light |
| --- | --- |
| <img src="https://raw.githubusercontent.com/wlmosv-png/TGAutoSign/master/docs/assets/shot-targets-dark.png" alt="Targets dark" width="360"> | <img src="https://raw.githubusercontent.com/wlmosv-png/TGAutoSign/master/docs/assets/shot-targets-light.png" alt="Targets light" width="360"> |

### Settings

| Dark | Light |
| --- | --- |
| <img src="https://raw.githubusercontent.com/wlmosv-png/TGAutoSign/master/docs/assets/shot-settings-dark.png" alt="Settings dark" width="360"> | <img src="https://raw.githubusercontent.com/wlmosv-png/TGAutoSign/master/docs/assets/shot-settings-light.png" alt="Settings light" width="360"> |

</details>

## What it does

- **Tap once, it learns** — tap the bot's check-in button once and it replays daily, automatically. It keeps up even when the button's callback data changes.
- **Text commands too** — set a bot ID plus a command (e.g. `/checkin`) and it sends on schedule.
- **Group & channel check-ins** — group IDs are supported; replies are read from group messages.
- **Your schedule** — signing window · per-target random slots · minimum spacing · make-up deadline (23:00 by default) · pause a target for a week.
- **Rate-limit friendly** — on failure it backs off 5m → 15m → 45m → 2h → 4h, waits out `FLOOD_WAIT` exactly as the server asks, and catches up when the network returns.
- **Block what you don't want** — keyword / regex rules (matched against bot replies and button labels) · block a whole bot · freeze a single target. Network-learned hits wait for your confirmation.
- **Multi-account, fully isolated** — targets and signed-state are kept per account; targets can be copied across accounts.
- **Daily summary** — one message a day to your own Saved Messages (no system notifications); an extra alert after 3 consecutive failing days.
- **Cross-client sync** — the official client and third-party clients share targets and signed state.
- **Bilingual UI** — English out of the box on English devices; switchable in Settings.
- **Local by design** — no server, no telemetry; the update check is the only outbound call and can be disabled.

---

## Supported clients

The module matches by host package first, then falls back to flag-class capability — it only injects on a match.

<sub>**Requires** root + LSPosed (libxposed **API 102** or newer — see LSPosed Manager → Settings → About). **Not supported**: non-root devices, Telegram X, standalone server deployment.</sub>

| Client | Package | Status |
| --- | --- | --- |
| Telegram (Play / default) | `org.telegram.messenger` | ✅ **tested on 13.3.1**; auto-adapts |
| Telegram (direct APK) | `org.telegram.messenger.web` | ✅ **tested on 13.4.0**; auto-adapts |
| Nagram (NextAlone) | `xyz.nextalone.nagram` | ✅ tested on 12.10.3 |
| Nagram XF | `fork.risin42.nagramx` | ✅ tested |
| ExteraLess (ExteraGram fork) | `com.exteraless.app` | ✅ tested on 12.10.5 |
| Mercurygram | `it.belloworld.mercurygram` | ✅ tested on 12.10.3.1 |
| Turrit | `org.telegram.group` | ✅ tested on 1.9.0.4.2 |
| Nnngram (NextAlone) | `xyz.nextalone.nnngram` | ✅ tested on 12.10.6 |
| AyuGram | `com.radolyn.ayugram` | ✅ tested |
| Nagram / NagramX / NagramNX | `nu.gpu.nagram` etc. | ✅ tested |
| Other Telegram-Android forks | any | injects if flag classes are intact |
| Telegram X | — | ❌ not injected (different core) |

**Version adaptation** — Telegram reshuffles internal class names every major release, and different channels (Play / direct) of the same version use different names. The module **resolves the host itself at runtime** (parsing the APK's dex by structural fingerprint), caches the result locally, and skips rescanning on the next launch — **no module update needed after a Telegram update**. If resolution fails it explicitly reports "host not supported" and keeps only `/jmb` commands and button learning — it never reports a fake success. See [Architecture](docs/ARCHITECTURE.md).

Verified on Telegram **12.10.x / 13.0.x / 13.1.x / 13.2.x / 13.3.x**.

> ⚠️ **Scope**: LSPosed only enables the official client by default. If you use a third-party client, tick **that client** in the module's scope as well.

---

## 30-second setup

1. Install the APK → **LSPosed** → **Modules** → enable **TGAutoSign**
2. Tick your Telegram client under **Scope**
3. Fully stop Telegram, then reopen it
4. Send `/jmb` in any chat → go to the bot chat and **tap its check-in button once**

> Done — it signs daily from then on. Send `/jmb` anytime to check status or change settings.

---

## FAQ

**Q: Nothing happens after installing, `/jmb` doesn't open**
Is the module enabled in LSPosed? Is the scope ticked? **Fully stop Telegram** and reopen it (not just pressing Home).

**Q: Check-in isn't working / status stuck at "unconfirmed"**
Run `/jmb → Self-check`. If all anchors are green, the module is fine — the issue is the bot's reply wording.

**Q: It says "reply not recognized, add a keyword"**
The bot replied but the wording isn't in the word list. Check `/jmb → Unrecognized replies`, then add one under `Settings → Verdict keywords`.

**Q: I set 12:00, why did it sign at another time?**
The schedule isn't the only trigger. Opening Telegram, network recovery, and entering the window all trigger it. As long as today is unsigned, any trigger will do it.

**[Full FAQ →](docs/FAQ.md)** · [Architecture →](docs/ARCHITECTURE.md) · [Building →](docs/BUILDING.md) · [Privacy →](PRIVACY.md) · [Security →](SECURITY.md) · [Contributing →](CONTRIBUTING.md)

---

## 更新日志 · Changelog

### v1.7.6 (176) — 2026-12-29

**新增功能**: Added batch text messaging. · Added opening a target's chat. · Added automatic release of pending-confirmation targets after cooldown. · Added a dedicated trigger path for automatic retry.

**Improved**: Automatic retry now respects per-target fixed times. · Opening Telegram no longer gets blocked by the auto-check cooldown. · Fixed-time gating is now evaluated per target. · Menu and icon reorganization.

**Fixed**: Fixed send spacing failing after the process resumes from system freeze. · Fixed wrong account attribution for send-triggered checks. · Fixed automatic retry re-sending targets already signed today. · Fixed targets being re-marked pending right after automatic release. · Fixed missing pending timestamps preventing automatic release. · Fixed leftover pending-timestamp keys after target deletion. · Fixed batch messaging getting stuck in queued state. · Fixed duplicate queueing of the same target during the send-slot wait.

**测试**: Added logic tests and source-level guards.

### v1.7.5 (175) — 2026-12-15

**判定体系**: Reworked sign-in reply verdict to separate sign context from success evidence. · Added reply-association context pass-through across all verdict entry points. · Added a context-release decision for reliable reply association. · Added action-completion as a success evidence class. · Clarified the boundary between acknowledgment and completion; acknowledgment is not treated as success.

**安全守卫**: Preserved and reinforced failure-evidence priority. · Preserved negation, announcement, tutorial, help, and panel filtering. · Strengthened persistence safety gating.

**测试与验证**: Added dedicated tests for trigger-context binding. · Completed on-device verification.

**Telegram 兼容性**: Reworked internal host symbol identification to reduce reliance on a fixed package structure. · Improved the symbol cache with host build fingerprint validation. · Improved automatic retry and recovery after symbol resolution failures. · Added a timeout for host structure parsing and improved exception handling. · Improved compatibility diagnostics for locating issues caused by host version changes.

**多账号管理**: Fixed incorrect account counts in some environments. · Unified the source of truth for real account slots and their statistics. · Improved detection and handling of non-contiguous account slots. · Fixed phantom account entries caused by abnormal account counts reported by the host.

**签到目标与数据展示**: Fixed inconsistency between account statistics and target counts. · Improved data consistency in multi-account scenarios. · Improved account identification and diagnostic information.

**稳定性与测试**: Added host compatibility regression checks. · Improved tests for account identification and candidate matching. · Added checks for safe handling in abnormal scenarios. · Integrated the above checks into the build verification pipeline.

[Full changelog →](https://github.com/wlmosv-png/TGAutoSign/blob/master/CHANGELOG.md)

## License

Licensed under **GPLv3**. For personal use with your own accounts.
Please respect Telegram's Terms of Service and each group's / bot's rules.

---

<p align="center"><sub>Made by wlmosv · <a href="https://github.com/wlmosv-png/TGAutoSign">a star keeps it going</a></sub></p>
