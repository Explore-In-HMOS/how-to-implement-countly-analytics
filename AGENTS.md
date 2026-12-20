# How to Implement Countly Analytics in HarmonyOS Wearable Apps

HarmonyOS smart watch sample ("CountlyWatch") that integrates the Countly HarmonyOS SDK 26.1.0. The SDK starts in `AbilityStage.onCreate` with automatic sessions (60 s updates), automatic view tracking and an event queue of 10; the page records a simple event, a sum event and a segmented event, flushes the queues, toggles offline mode and shows SDK state, request queue, network state and the SDK log. Part of the [Explore-In-HMOS sample catalog](https://github.com/Explore-In-HMOS/hmos-index).

## Project

| | |
|---|---|
| Platform | Smart wearable (HarmonyOS watch), `deviceTypes: ["wearable"]` |
| Language | ArkTS with ArkUI, Stage model, custom `AbilityStage` (`srcEntry` in `module.json5`) |
| SDK | Compatible 6.0.1(21), target 6.1.1(24) (`build-profile.json5`) |
| Third-party | `countly-sdk-hos` 26.1.0, byte-code HAR at `entry/libs/countly-sdk-hos-26.1.0.har` (`file:` dependency in `entry/oh-package.json5`, MIT) |
| Kits | Ability Kit (`AbilityStage`), Network Kit (`connection.hasDefaultNetSync`), ArkTS (`util.TextDecoder`) |
| Permissions | `ohos.permission.INTERNET`, `ohos.permission.GET_NETWORK_INFO` |
| Tested on | Huawei Watch 5 |

## Layout

| Path | Role |
|---|---|
| `entry/src/main/ets/myabilitystage/MyAbilityStage.ets` | Calls `startCountly(this.context)` |
| `entry/src/main/ets/countly/CountlySetup.ets` | Reads `countly.json`, builds `CountlyConfig`, `Countly.initShared`; `CountlyMonitor` keeps state and log for the page |
| `entry/src/main/ets/pages/Index.ets` | Event buttons, Flush Now, offline switch, counters, log |
| `entry/src/main/ets/common/Constants.ets` | Config file name, offline placeholders, queue size, intervals |
| `entry/src/main/resources/rawfile/countly.json` | `serverUrl` and `appKey` |

## Before it runs

- `countly.json` ships with the placeholders `your_countly_server_url` and `your_countly_app_key`. Put a real server URL and app key there, or set both to empty strings: the app enters offline mode only when one of them is empty, so the placeholders as shipped are sent to the SDK as a real server.
- Never commit a real app key.

## Build and run

1. Open the repository root in DevEco Studio 6.0 or later with the API 21+ SDK; the first sync runs `ohpm install` and resolves the local HAR.
2. Signing: `signingConfigs` in `build-profile.json5` is empty on purpose. Use File > Project Structure > Signing Configs > Automatically generate signature, or a manual profile with the watch UDID.
3. Build: Build > Build Hap(s), or `hvigorw assembleHap --mode module -p product=default` with the DevEco command line tools.
4. Run on a watch or the emulator. Device setup: [Run on a Smart Wearable](https://github.com/Explore-In-HMOS/hmos-index/blob/main/docs/GETTING_STARTED.md#5-run-on-a-smart-wearable).

## Conventions

- Keep SDK init in `AbilityStage`, not in `EntryAbility`, so the first session and view of a cold start are recorded. `Countly.initShared` is idempotent.
- When the SDK appears on OHPM, switch the dependency to `"countly-sdk-hos": "^26.1.0"` and remove the HAR.
- Write "HarmonyOS", never "HarmonyOS NEXT" or "Harmony OS", in code, strings and docs.
- The first line of `README.md` is the catalog index note; keep it first. README titles use "How To ..." with every word capitalized.
- Never commit signing material (`*.p12`, `*.cer`, `*.p7b`).
- License: MIT, `Copyright (c) <year> Explore-In-HMOS`.
