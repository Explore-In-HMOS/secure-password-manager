# Secure Password Manager

HarmonyOS smart watch app that stores account passwords in Asset Store Kit. Screens: menu, add password (account, password, labels), list with swipe to delete, and a detail page that is meant to show the secret after the lock screen password is entered. Part of the [Explore-In-HMOS sample catalog](https://github.com/Explore-In-HMOS/hmos-index).

## Project

| | |
|---|---|
| Platform | Smart wearable (HarmonyOS watch); also declares phone, `deviceTypes: ["phone", "wearable"]`. The UI uses `ArcList` and `ArcButton`, made for round screens |
| Language | ArkTS with ArkUI, Stage model, `Navigation` with a route map |
| SDK | HarmonyOS 5.1.0(18), target and compatible (`build-profile.json5`); `modelVersion` 5.1.0 |
| Kits | Asset Store Kit (`asset`), User Authentication Kit (`userAuth`), ArkTS (`util` text encoding), ArkUI (`ArcList`, `ArcButton`), Basic Services Kit |
| Permissions | `ohos.permission.STORE_PERSISTENT_DATA` (for `IS_PERSISTENT`), `ohos.permission.ACCESS_BIOMETRIC` (for `userAuth`) |
| Bundle | `com.hmosdemos.wearable.secure_password_manager` |
| Tested on | Huawei Watch 5 |

## Layout

| Path | Role |
|---|---|
| `entry/src/main/ets/pages/Main.ets` | Root `Navigation`; pushes route `Page` |
| `entry/src/main/ets/pages/Index.ets` | Menu page (route name `Page`) |
| `entry/src/main/ets/pages/AddPage.ets`, `ListPage.ets`, `QueryResultPage.ets` | Add, list and delete, secret detail |
| `entry/src/main/ets/model/AssetModel.ets` | Every Asset Store call: add, remove, update, query, `preQuery`, `postQuery` |
| `entry/src/main/ets/utils/Helper.ets` | `getAuthTokenCallback` (PIN widget), conversion to `AssetItem` |
| `entry/src/main/ets/utils/GlobalContex.ets` | Singleton with the UI context and ability context, set in `EntryAbility` (file name has a typo) |
| `entry/src/main/resources/base/profile/route_maps.json` | Route names and builders |
| `diagrams/process.png` | Flow diagram used in the README |

## Before it runs

- The watch needs a lock screen password: assets are added with `AuthType.ANY`, and reading a secret asks for the PIN at trust level `ATL3`.

## How a secret is stored and read

- Alias is the account name and must be unique; error 24000003 means that it already exists, 24000002 that nothing was found.
- Labels are split at `;`, sorted, limited to 4 and saved in `DATA_LABEL_NORMAL_1` to `_4`.
- The list query returns attributes only. A secret needs `preQuery` (challenge), then `userAuth` (token), then `query` with `RETURN_TYPE` `ALL`, then `postQuery` to close the session.
- `QueryResultPage.init()` starts from `aboutToAppear`, but the account arrives in `NavDestination.onReady`, which comes later. Check this order first if the secret does not show.
- `IS_PERSISTENT` keeps the assets after the app is uninstalled.

## Build and run

1. Open the repository root in DevEco Studio 5.1 or later; the first sync runs `ohpm install`.
2. Signing: `signingConfigs` in `build-profile.json5` is empty on purpose. Use File > Project Structure > Signing Configs > Automatically generate signature, or a manual profile with the watch UDID.
3. Build: Build > Build Hap(s), or `hvigorw assembleHap --mode module -p product=default` with the DevEco command line tools.
4. Run on a watch. Device setup: [Run on a Smart Wearable](https://github.com/Explore-In-HMOS/hmos-index/blob/main/docs/GETTING_STARTED.md#5-run-on-a-smart-wearable).

## Conventions

- Never log passwords, tokens or challenges.
- New pages need an entry in `route_maps.json` and an exported `@Builder`.
- `entry/src/test/`, `entry/src/ohosTest/` hold only the DevEco template tests. They import `@ohos/hypium`, which no `oh-package.json5` declares: add it to `devDependencies` before running tests.
- Write "HarmonyOS", never "HarmonyOS NEXT" or "Harmony OS", in code, strings and docs.
- The first line of `README.md` is the catalog index note; keep it first.
- Never commit signing material (`*.p12`, `*.cer`, `*.p7b`).
- License: MIT, `Copyright (c) <year> Explore-In-HMOS`.
