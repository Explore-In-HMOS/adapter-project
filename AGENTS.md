# Huawei Wearable Adapter Solution

Adapter kit for writing one JavaScript wearable app that runs on both SportWatch (Lite Wearable) devices and HarmonyOS smart watches (JS projects only, not ArkTS). It has three parts: 14 wrapper HAR libraries (`@hwbundle/*`) that detect the platform at runtime and call either the lite `@system.*` API or the smart watch `@ohos.*` API behind one signature; `generator.js`, a Node script that converts a lite JS project into a smart watch JS project or back; and a demo app (`lite-app/`) with its generated counterpart (`smart-app/`), whose pages exercise every wrapper (crypto, screen lock, storage, geolocation, app info, battery, file, device, configuration, sensor, brightness, vibrator, Wear Engine messaging). Part of the [Explore-In-HMOS sample catalog](https://github.com/Explore-In-HMOS/hmos-index).

## Project

| | |
|---|---|
| Platform | `lite-app/`: SportWatch (Lite Wearable), `deviceType: ["liteWearable"]`. `smart-app/`: smart wearable (HarmonyOS watch), `deviceType: ["wearable"]`, `designWidth: 466` |
| Language | JavaScript with HML and CSS (FA model JS framework, `config.json`); no ArkTS |
| SDK | HarmonyOS 5.0.0(12), compatible (`build-profile.json5` of both projects); `modelVersion` 5.1.0 |
| Wrapper libraries | `@hwbundle/` `app`, `battery`, `brightness`, `configuration`, `cryptoframework`, `device`, `file`, `geolocation`, `router`, `screenlock`, `sensor`, `storage`, `vibrator`, `wearengine`, linked as `file:../hars/<name>.har` in each project's `oh-package.json5` |
| Permissions | Same in both `config.json`: `ohos.permission.READ_HEALTH_DATA`, `ohos.permission.ACTIVITY_MOTION`, `ohos.permission.LOCATION`, `ohos.permission.APPROXIMATELY_LOCATION`, `ohos.permission.VIBRATE` |
| Bundle name | `com.hmosdemos.showoff` (both projects) |
| Generator | Node.js, no dependencies (`fs`, `path`) |

## Layout

| Path | Role |
|---|---|
| `hars/*.har` | Prebuilt wrapper libraries (tgz). Each `package/index.js` checks `featureAbility.getContext()` (`isSmart()`) and dispatches to `@system.*` or `@ohos.*`; `wearengine.har` bundles `dist/wearengine-lite.js` and `dist/wearengine-smart` |
| `generator.js` | `node generator.js <gen-smart\|gen-lite> <source> <target>` |
| `getting-started.md` | Step-by-step guide linked from the README |
| `lite-app/entry/src/main/config.json` | Lite project config: pages, permissions, `supportLists` metadata |
| `lite-app/entry/src/main/js/MainAbility/pages/` | Demo pages, one folder per wrapper; `index/` is the menu |
| `lite-app/entry/src/main/js/MainAbility/pages/wear-engine/index.js` | Wear Engine P2P demo (`P2pClient`, `Message`, `Builder`) |
| `smart-app/` | Output of `gen-smart` from `lite-app/`; the JS sources are identical, only `config.json` differs |

## How the generator works

- Copies the source project to the target folder, skipping `.git`, `oh_modules`, `.idea`, `.cache`, `.hvigor`, and deletes the source `build/` folder first.
- Rewrites `build-profile.json5` as plain JSON (trailing commas stripped, comments must not be present or `JSON.parse` fails).
- Rewrites `entry/src/main/config.json`: `gen-smart` sets `deviceType: ["wearable"]`, ability `launchType`, `skills`, `visible`, `js[0].window`, `mainAbility`, `package`; `gen-lite` sets `deviceType: ["liteWearable"]` and removes those keys.
- Comments out every direct `@ohos.*` or `@system.*` import in the target's `.js` files and prints the file; app code must import only `@hwbundle/*`.
- Warns about `BigInt` (not supported on SportWatch devices) and, when `@hwbundle/wearengine` is used, prints the fingerprint, `HiWearMainAbility`, `launchType: singleton` and `wearEngineRemoteAppNameList` steps that must be done by hand.
- Run it from the folder that contains both projects (the workspace root here), since paths are resolved from `process.cwd()`.

## Before it runs

| Placeholder | File | Value |
|---|---|---|
| `PHONE_APP_PACKAGE_NAME`, `PHONE_APP_FINGERPRINT` (empty strings) | `lite-app/` and `smart-app/` `entry/src/main/js/MainAbility/pages/wear-engine/index.js` | Package name and SHA-256 fingerprint (without `:`) of the phone app |
| `MOBILEPACKAGENAME:MOBILEFINGERPRINT` | `supportLists` in both `config.json` | Phone package and fingerprint, only needed on lite devices without `setPeerFingerPrint` |

- Wear Engine also needs the Huawei Health app on a paired phone and a matching phone app.

## Build and run

1. Open `lite-app/` or `smart-app/` (not the repository root) in DevEco Studio 5.0 or later; `ohpm install` resolves the HARs from `../hars/`.
2. Signing: `signingConfig` is `default` with no `signingConfigs` entry; generate a signature in File > Project Structure > Signing Configs.
3. Build: `hvigorw assembleHap --mode module -p product=default` in the project folder.
4. Device setup: [Run on a SportWatch](https://github.com/Explore-In-HMOS/hmos-index/blob/main/docs/GETTING_STARTED.md#6-run-on-a-sportwatch) and [Run on a Smart Wearable](https://github.com/Explore-In-HMOS/hmos-index/blob/main/docs/GETTING_STARTED.md#5-run-on-a-smart-wearable).
5. Regenerate `smart-app/` after changing `lite-app/`: `node generator.js gen-smart lite-app smart-app` (deletes nothing in an existing target; remove it first for a clean copy).

## Conventions

- App code imports only `@hwbundle/*`; platform-specific APIs that exist on one platform only are out of scope.
- The HAR sources are not in this repo; only the built `.har` files are. Change them elsewhere and replace the files.
- Write "SportWatch (Lite Wearable)" and "HarmonyOS" (never "HarmonyOS NEXT") in docs and generator messages. Keep `liteWearable` as an identifier.
- The first line of `README.md` is the catalog index note; keep it first.
- Never commit signing material (`*.p12`, `*.cer`, `*.p7b`) or real fingerprints.
- License: MIT, `Copyright (c) <year> Explore-In-HMOS`.
