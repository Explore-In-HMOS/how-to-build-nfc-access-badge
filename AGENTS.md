# How to Build an NFC Access Badge

HarmonyOS smart watch codelab for NFC reader mode. While the app is in the foreground, `EntryAbility` registers `tag.on('readerMode', ...)` for NFC-A/B/F/V; each `TagInfo` is handed to the page through a static dispatcher, and the service reads the NDEF message (from the `TagInfo` snapshot extras, or by connecting with `tag.getNdef` and `readNdef`), parses a `badgeId|holder|door|access` text payload and grants access only for door `LAB-A` with level `staff`. A four-page `Swiper` shows ready/scan, badge result, tag diagnostics (connection, timeout, max transmit size, record count, UID, technologies, NFC-A SAK/ATQA) and a bounded debug log. A "Scan" button runs a deterministic demo badge without NFC hardware. Part of the [Explore-In-HMOS sample catalog](https://github.com/Explore-In-HMOS/hmos-index).

## Project

| | |
|---|---|
| Platform | Smart wearable (HarmonyOS watch), `deviceTypes: ["wearable"]` |
| Language | ArkTS with ArkUI, Stage model, single page (`pages/Index`) with a `Swiper` |
| SDK | HarmonyOS 6.0.1(21), target and compatible (`build-profile.json5`) |
| Kits | Connectivity Kit (`tag`: reader mode, `NdefTag`, `NfcATag`), Ability Kit (`bundleManager.ElementName`), Basic Services Kit, Performance Analysis Kit (`hilog`) |
| SysCaps | `SystemCapability.Communication.NFC.Core`, `SystemCapability.Communication.NFC.Tag` added in `entry/src/main/syscap.json` |
| Permissions | `ohos.permission.NFC_TAG` |
| Third-party packages | None |
| Tested on | Huawei Watch 5 |

## Layout

| Path | Role |
|---|---|
| `entry/src/main/ets/entryability/EntryAbility.ets` | Builds the `ElementName`, registers reader mode in `onForeground`, unregisters in `onBackground` and `onWindowStageDestroy`; checks `canIUse('SystemCapability.Communication.NFC.Tag')` first |
| `entry/src/main/ets/services/NfcTagDispatcher.ets` | Static bridge from ability callbacks to the page listener; holds one pending tag or error until a listener is set |
| `entry/src/main/ets/services/NfcAccessBadgeService.ets` | Demo profile, NDEF snapshot and live read, payload parsing, access policy (`ALLOWED_DOOR_ID`, `ALLOWED_ACCESS_LEVEL`), NFC-A metadata, UID formatting |
| `entry/src/main/ets/services/NfcDebugLogger.ets` | Mirrors events to `hilog` and a bounded in-app log buffer |
| `entry/src/main/ets/pages/Index.ets` | `Swiper` UI, scan state, Scan (demo), Clear and Clear logs buttons |
| `entry/src/main/resources/base/element/` | All UI strings, colors and sizes (`$r('app.string.*')`, `app.float.*`, `app.color.*`) |

## Before it runs

- A real scan needs a watch with NFC tag support and an NDEF tag holding a text record like `HW-WATCH-042|Alex Chen|LAB-A|staff`. The emulator only supports the demo scan.
- Reader mode works only while the app is in the foreground.

## Build and run

1. Open the repository root in DevEco Studio 6.0.1 or later.
2. Signing: `signingConfigs` in `build-profile.json5` is empty on purpose. Use File > Project Structure > Signing Configs > Automatically generate signature.
3. Build: Build > Build Hap(s), or `hvigorw assembleHap --mode module -p product=default`.
4. Run on a watch: [Run on a Smart Wearable](https://github.com/Explore-In-HMOS/hmos-index/blob/main/docs/GETTING_STARTED.md#5-run-on-a-smart-wearable).

## Conventions

- Write "HarmonyOS", never "HarmonyOS NEXT" or "Harmony OS", in code, strings and docs.
- The first line of `README.md` is the catalog index note; keep it first. README titles use "How To ..." with every word capitalized.
- Always pair `tag.on('readerMode')` with `tag.off` on background/destroy, and reset the NDEF connection after each read.
- Keep UI text in resources, not hard-coded.
- Never commit signing material (`*.p12`, `*.cer`, `*.p7b`).
- License: MIT, `Copyright (c) <year> Explore-In-HMOS`.
