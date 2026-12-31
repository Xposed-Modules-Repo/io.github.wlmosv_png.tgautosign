<div align="center">

<p align="center">
  <a href="https://github.com/wlmosv-png/TGAutoSign/releases/download/176-1.7.6/TGAutoSign-v11-showcase.mp4"><img src="https://raw.githubusercontent.com/wlmosv-png/TGAutoSign/master/docs/assets/showcase-v11-cover.jpg" alt="Watch the 60-second showcase · 1080p / 60 FPS / sound" width="100%"></a>
</p>

<p align="center"><a href="https://github.com/wlmosv-png/TGAutoSign/releases/download/176-1.7.6/TGAutoSign-v11-showcase.mp4">Watch the 60-second showcase · 1080p / 60 FPS / sound</a></p>

</div>

<div align="center">

<h1>TGAutoSign</h1>
<p><a href="https://github.com/Xposed-Modules-Repo/io.github.wlmosv_png.tgautosign/blob/main/README.md">中文</a> · <b>English</b></p>
<h3>Learn once. Let it handle the routine.</h3>
<p>Learn a button · Schedule each target · Confirm the reply</p>
<p><a href="https://github.com/Xposed-Modules-Repo/io.github.wlmosv_png.tgautosign/releases/latest"><img src="https://img.shields.io/github/v/release/Xposed-Modules-Repo/io.github.wlmosv_png.tgautosign?label=release&labelColor=18232d&color=3b877e&style=flat" alt="Release"></a>
<a href="https://github.com/Xposed-Modules-Repo/io.github.wlmosv_png.tgautosign/releases"><img src="https://img.shields.io/github/downloads/Xposed-Modules-Repo/io.github.wlmosv_png.tgautosign/total?label=downloads&labelColor=18232d&color=3b877e&style=flat" alt="Downloads"></a>
<a href="https://github.com/wlmosv-png/TGAutoSign/stargazers"><img src="https://img.shields.io/github/stars/wlmosv-png/TGAutoSign?label=Stars&labelColor=18232d&color=3b877e&style=flat" alt="Stars"></a>
<a href="https://github.com/libxposed/api"><img src="https://img.shields.io/badge/libxposed-API%20102%2B?label=libxposed&labelColor=18232d&color=3b877e&style=flat" alt="API"></a>
<a href="https://github.com/wlmosv-png/TGAutoSign/blob/master/LICENSE"><img src="https://img.shields.io/badge/license-GPLv3?label=license&labelColor=18232d&color=3b877e&style=flat" alt="License"></a>
<a href="https://t.me/+V2Oyu8pSubs4ZjE0"><img src="https://img.shields.io/badge/Telegram-Community?logo=telegram&labelColor=18232d&color=3b877e&style=flat" alt="Community"></a></p>
<p><a href="https://github.com/Xposed-Modules-Repo/io.github.wlmosv_png.tgautosign/releases/latest"><b>Download APK</b></a> &nbsp; · &nbsp; <a href="https://github.com/wlmosv-png/TGAutoSign/blob/master/CHANGELOG.md"><b>Changelog</b></a> &nbsp; · &nbsp; <a href="https://github.com/wlmosv-png/TGAutoSign/blob/master/docs/FAQ.md"><b>FAQ</b></a> &nbsp; · &nbsp; <a href="https://github.com/wlmosv-png/TGAutoSign"><b>Source</b></a></p>
<p>Inside Telegram. Managed with <code>/jmb</code>.</p>
<sub>by wlmosv · Android 8.0+ · Root · libxposed API 102+</sub>

</div>

---

## Start here

1. Install the official APK, enable the module and select your actual Telegram client in the framework's **scope**.
2. Fully stop and reopen Telegram. Send `/jmb` in a chat to open the control panel.
3. Perform one manual check-in. Depending on learning/confirmation settings, review the captured candidate in **Pending adds** and select the matching button, or allow a matching target to be added directly. Web/game links are not callback check-in buttons.
4. Check the target list, configure the account's time window or a target's fixed time, and enable the automation you want. Adding a target is not proof that an automatic check-in has succeeded.

## What it does

| Capability | Current behavior |
| --- | --- |
| Button learning | Capture a manual check-in, confirm pending candidates or add directly according to settings. Track the latest bot panel instead of blindly reusing stale button data. |
| Multiple action types | Callback buttons, text commands, group/channel targets and six Telegram media-emoji types: dice, darts, bowling, football, slot machine and basketball. |
| Two scheduling levels | Account-level window with per-target slots/spacing, plus fixed times for individual targets. Automatic retries also respect target fixed times; one future target does not delay all other eligible targets. |
| Reply-based results | Sending is not success. Reliable reply association plus valid completion evidence determines the result; acknowledgments such as “processing” remain unconfirmed. Failure and non-result filters still apply. |
| Recovery and limits | Network recovery and enabled startup checks can trigger eligible work. Pending-confirmation targets may retry after 20 minutes, subject to send/retry limits, backoff and other gates. Already-signed targets are skipped. |
| Ordered sends | Actual sends claim slots at least 1.5 seconds apart, including after a process freeze. This is a minimum interval, not a promised throughput. Server rate limits still apply. |
| Account isolation | Targets, settings and signed-state are per account. Copy target definitions to another account without copying today's signed result. |
| Target controls | Keyword/regex filtering, bot exclusion, target freeze/pause, manual retry and corrections; open a target's chat from the list. |
| Batch text | Queue the same text for configured targets of the current account, with cancellation and settlement. Not a broadcast to all chats or contacts. |
| Daily visibility | Saved Messages summaries, calendar/statistics, startup status, optional success sound, logs, rule testing and self-diagnostics. |
| Personalization and data | Eight palettes, light/dark appearance, Chinese/English UI, configuration export/import and automatic backups. Cross-client state exchange needs the corresponding root-side merge setup; it is not built-in cloud sync. |

## What changed in 1.7.6

- Batch text and direct target-chat navigation.
- Pending-confirmation cooldown release and a dedicated automatic-retry path, while retaining limits and backoff.
- Fixed-time checks at target level, corrected account attribution, duplicate suppression and ordered sends after process freeze.
- Version 1.7.5 introduced reply-context-aware result recognition. Neither update means every bot reply is guaranteed to be recognized.

[Read release details](https://github.com/wlmosv-png/TGAutoSign/releases/tag/176-1.7.6) · [Complete version history](https://github.com/wlmosv-png/TGAutoSign/blob/master/CHANGELOG.md)

## Screenshots

Previously exported module screenshots (`/jmb shots`), with placeholder target names. They were not recaptured against the current release in this refresh; menu details may differ. The video above is an animated illustration.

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

## Compatibility and limits

<details>
<summary>Compatibility details & supported clients</summary>

**Release verification:** the 1.7.6 changelog records **Telegram 13.4.6 (74211)**. Earlier releases record 13.3.1/13.4.0 and several forks. Historical tests are not fresh validation of every current client build.

| Client family | Scope / qualification |
| --- | --- |
| Official Telegram | `org.telegram.messenger`, `org.telegram.messenger.web`; scope must match the installed package. |
| Previously tested forks | Nagram, Nagram XF, ExteraLess, Mercurygram, Turrit, Nnngram, AyuGram and NagramNX variants; support depends on the actual build's structure. |
| Other Android forks | May work if compatible host structures are present; not guaranteed. |
| Telegram X / non-root / server hosting | Not supported. |

Host updates can trigger background structural resolution and local caching. **This reduces version-map dependence, not a promise of all future-version compatibility.** Resolution failure must be checked in self-diagnostics; keep logs for an issue. See [architecture](https://github.com/wlmosv-png/TGAutoSign/blob/master/docs/ARCHITECTURE.md).

</details>

## Privacy, networking and backups

<details>
<summary>Privacy, networking & backups</summary>

- No separate login code, account password or Telegram API credentials are requested. The module executes through the host client and inherits that process's capabilities; it is not technically unable to see messages.
- Check-in configuration and state are stored locally. Telegram actions still use Telegram's network. Update checks can be disabled; downloading an update also connects to the release host.
- **Optional external alerts** support ntfy / Bark / Webhook. If configured and used, notification text is sent to your endpoint. “The update check is the only network request” is not an accurate blanket claim.
- Exports, backups, root-side sync files and exported logs can contain sensitive target information or reply excerpts. Review before sharing; back up before clearing Telegram data or uninstalling it.
- Respect Telegram and bot/group rules. Automation is **not zero-risk**, and background execution depends on the host process and Android power management.

[Privacy details](https://github.com/wlmosv-png/TGAutoSign/blob/master/PRIVACY.md) · [Security and official signing fingerprint](https://github.com/wlmosv-png/TGAutoSign/blob/master/SECURITY.md)

</details>

## FAQ

<details>
<summary>Troubleshooting & common questions</summary>

**No panel?** Check framework support, module enablement and the actual client's scope, then fully restart Telegram.

**Tapped a button but no target?** Check Pending adds, learning switches, match rules and exclusions. A candidate can require confirmation.

**Green anchors but no result?** Healthy hooks alone do not prove correct account attribution, successful sending or a valid bot reply. Check the target's status, current-round evidence and logs; inspect Unrecognized replies before adding precise rules.

**Why did it sign at a different time?** Separate the account window from an individual fixed time. Opening Telegram, recovery and retries are triggers, not blanket exemptions from target gates. Manual operations are distinct from automatic retries.

**Does turning off the timer stop everything?** No. Startup/recovery checks may remain active. Pause/freeze or disable the relevant targets/accounts and review other automatic triggers.

**Cross-client sync not working?** Installing two clients alone does not configure file merging; check the root-side bridge. Export/import is a separate migration path.

[Full FAQ](https://github.com/wlmosv-png/TGAutoSign/blob/master/docs/FAQ.md) · [Build instructions](https://github.com/wlmosv-png/TGAutoSign/blob/master/docs/BUILDING.md) · [Contributing](https://github.com/wlmosv-png/TGAutoSign/blob/master/CONTRIBUTING.md)

</details>

## Download and verify

Use [official releases](https://github.com/Xposed-Modules-Repo/io.github.wlmosv_png.tgautosign/releases/latest) or the [source repository's releases](https://github.com/wlmosv-png/TGAutoSign/releases). Compare the APK checksum with that release's `sha256sum.txt` and the signing certificate with [SECURITY.md](https://github.com/wlmosv-png/TGAutoSign/blob/master/SECURITY.md); an APK checksum and a signing-certificate fingerprint are different values.

```sh
sha256sum TGAutoSign-*.apk
apksigner verify --print-certs TGAutoSign-*.apk
```

<details>
<summary>Release history · expand details</summary>

## 更新日志 · Changelog

### v1.7.7 (177) — 2026-12-31

**新增功能**: Redrawed the TGA command dock as a canvas capsule. · Terminal-style intercept animation for commands. · Project discovery card and themed three-project dialog. · Log model v2: channel separation, event codes, unified query. · Dock toggle moved to Appearance. · Original artwork for recommended project icons.

**Improved**: Log noise reduction and per-channel quotas. · Interface and rendering performance. · Settings descriptions audited against real behavior. · Documentation and homepage refresh.

**Fixed**: Intercept \/jmb before local message creation. · Stop suppressing fresh \/jmb. · Dock attach fixed. · Clean \/jmb interception without send-error bubble. · Honor ignored-today in pending scan. · Scope fork host map by exact versionCode. · Isolate account state and make imports and batch recovery safe. · Stop stale batch work and validate cached account rules. · Log page integrity and stability. · Scope automatic recovery to due targets. · Scope reminder evidence, persist progress expiry, isolate server waits and day-bound retry state. · Fence stale callbacks, isolate queue owners and preserve confirmed success. · Gate pending retries on evidence, preserve budgets and reject ambiguous peer replies. · Reject group quote-mismatch fallback. · Scope verdicts to the bound target. · Key dedup by account. · Align newest-gap disambiguation. · Scope hit words to the bound target.

**测试**: Regression suite expanded. · Gates and install verification.

### v1.7.6 (176) — 2026-12-29

**新增功能**: Added batch text messaging. · Added opening a target's chat. · Added automatic release of pending-confirmation targets after cooldown. · Added a dedicated trigger path for automatic retry.

**Improved**: Automatic retry now respects per-target fixed times. · Opening Telegram no longer gets blocked by the auto-check cooldown. · Fixed-time gating is now evaluated per target. · Menu and icon reorganization.

**Fixed**: Fixed send spacing failing after the process resumes from system freeze. · Fixed wrong account attribution for send-triggered checks. · Fixed automatic retry re-sending targets already signed today. · Fixed targets being re-marked pending right after automatic release. · Fixed missing pending timestamps preventing automatic release. · Fixed leftover pending-timestamp keys after target deletion. · Fixed batch messaging getting stuck in queued state. · Fixed duplicate queueing of the same target during the send-slot wait.

**测试**: Added logic tests and source-level guards.

[Full changelog →](https://github.com/wlmosv-png/TGAutoSign/blob/master/CHANGELOG.md)

</details>

## License

GPLv3. For personal learning and accounts you control. Follow Telegram's terms and each bot/group's rules.

Author **wlmosv** · [Source / Issues](https://github.com/wlmosv-png/TGAutoSign) · [Community](https://t.me/+V2Oyu8pSubs4ZjE0)
