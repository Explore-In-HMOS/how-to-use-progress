# How to use and implement the progress component

HarmonyOS smart watch codelab for the ArkUI `Progress` component. A vertical `Swiper` holds five progress types (Linear, Capsule, Ring, ScaleRing, Eclipse); each is a horizontal `Swiper` with the progress view first and a settings page second (smooth effect, scan effect, status, stroke width, scale count, percentage, depending on the type). One shared timer drives all of them from 0 to 20 and starts over. Part of the [Explore-In-HMOS sample catalog](https://github.com/Explore-In-HMOS/hmos-index).

## Project

| | |
|---|---|
| Platform | Smart wearable (HarmonyOS watch), `deviceTypes: ["wearable"]` |
| Language | ArkTS with ArkUI, Stage model, single page with child components |
| SDK | Target HarmonyOS 5.1.0(18), compatible 5.0.2(14) (`build-profile.json5`) |
| Kits | ArkUI (`CounterComponent`, `CounterType` from `@kit.ArkUI`) |
| Permissions | None |
| Third-party packages | None |
| Tested on | Huawei Watch 5 |

## Layout

| Path | Role |
|---|---|
| `entry/src/main/ets/pages/Index.ets` | Vertical `Swiper` of the five components; owns the `@State timer` and starts it |
| `entry/src/main/ets/model/Timer.ets` | `@Observed` class: `goal = 20`, `progress` incremented every second, wraps to 0 |
| `entry/src/main/ets/components/Linear.ets` | `ProgressType.Linear`: smooth, scan, stroke width (1 to 25) |
| `entry/src/main/ets/components/Capsule.ets` | `ProgressType.Capsule`: smooth, scan, `showDefaultPercentage` |
| `entry/src/main/ets/components/Ring.ets` | `ProgressType.Ring` with a purple `LinearGradient`: smooth, scan, `ProgressStatus` PROGRESSING/LOADING, stroke width |
| `entry/src/main/ets/components/ScaleRing.ets` | `ProgressType.ScaleRing`: smooth, stroke width, `scaleCount` (60 to 150, step 10) |
| `entry/src/main/ets/components/Eclipse.ets` | `ProgressType.Eclipse`: smooth effect |
| `entry/src/main/resources/base/element/color.json` | `purple_gradient_1` to `_5` used by the Ring gradient |

## How the state flows

- `Index` holds `@State timer: Timer`; each component receives it as `@ObjectLink`, so the one `setInterval` in `Timer.start()` updates all five views.
- Style options are per-component `@State` fields bound to `Toggle` and `CounterComponent` controls on the second swiper page.
- The interval is never cleared; add cleanup if the page can be left.

## Build and run

1. Open the repository root in DevEco Studio 5.1 or later (README: 5.1.0.820).
2. Signing: `signingConfigs` in `build-profile.json5` is empty on purpose. Use File > Project Structure > Signing Configs > Automatically generate signature, or a manual profile with the watch UDID.
3. Build: Build > Build Hap(s), or `hvigorw assembleHap --mode module -p product=default`.
4. Run on a watch or the emulator. Device setup: [Run on a Smart Wearable](https://github.com/Explore-In-HMOS/hmos-index/blob/main/docs/GETTING_STARTED.md#5-run-on-a-smart-wearable).

## Conventions

- Write "HarmonyOS", never "HarmonyOS NEXT" or "Harmony OS", in code, strings and docs.
- The first line of `README.md` is the catalog index note; keep it first. README titles use "How To ..." with every word capitalized (the current title does not yet).
- Never commit signing material (`*.p12`, `*.cer`, `*.p7b`).
- License: MIT, `Copyright (c) 2025 Explore-In-HMOS`.
