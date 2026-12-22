# SportWatch Productivity Timer

SportWatch countdown timer with two pages: a fixed list of eight activities (Workout, Study, Deep Work, ...) and a 30-minute timer with a progress bar and Start, Stop and Refresh buttons. The watch vibrates when 30 seconds remain and when the countdown ends. Part of the [Explore-In-HMOS sample catalog](https://github.com/Explore-In-HMOS/hmos-index).

## Project

| | |
|---|---|
| Platform | SportWatch, `deviceType: ["liteWearable"]` in `entry/src/main/config.json` |
| Language | JavaScript with HML and CSS (lite JS framework). Not ArkTS: there is no `.ets` code and no `module.json5` |
| SDK | HarmonyOS 5.1.0(18) compatible, 5.1.1(19) target (`build-profile.json5`) |
| System modules | `@system.router`, `@system.vibrator` |
| Permissions | `ohos.permission.VIBRATE` |
| Supported devices | Huawei Watch GT 4/5/6, GT 4/5 Pro, Watch Fit 3/4, Watch D2, Watch Ultimate (README) |

## Layout

| Path | Role |
|---|---|
| `entry/src/main/config.json` | Bundle name, device type, page list, permissions |
| `entry/src/main/js/MainAbility/pages/index/index.js` | `todolist` array and navigation to the timer |
| `entry/src/main/js/MainAbility/pages/index/index.hml` | Task list |
| `entry/src/main/js/MainAbility/pages/timer/timer.js` | Countdown, progress and vibration logic |
| `entry/src/main/js/MainAbility/pages/timer/timer.hml` | Time text, progress bar, three buttons |

## How the timer works

- `total` and `remaining` are in seconds (1800). `start()` runs a one-second `setInterval` stored in the module-level `tick`; `running` guards against a second interval, because both `onInit` and `onShow` call `start()`.
- `pause()` clears the interval and keeps `remaining`; `reset()` also restores the 30:00 state and `vib30Done`.
- Vibration: `short` once at 30 seconds or less (`vib30Done`), `long` at the end.
- The selected activity is not passed to the timer page: every item opens the same 30-minute timer.
- Navigation uses `router.replace`, so the timer page has no list page to go back to.
- The page does not clear the interval in `onDestroy`; do that if you add navigation away from it.

## Build and run

1. Open the repository root in DevEco Studio 5.1.1 or later and let it sync.
2. `signingConfigs` in `build-profile.json5` is empty. Set up signing locally in DevEco Studio before installing on a device.
3. Build: Build > Build Hap(s), or `hvigorw assembleHap --mode module -p product=default` with the DevEco command line tools.
4. Run on a SportWatch emulator ([Previewer and emulator](https://github.com/Explore-In-HMOS/hmos-index/blob/main/docs/GETTING_STARTED.md#4-previewer-and-emulator)) or a physical device ([Run on a SportWatch](https://github.com/Explore-In-HMOS/hmos-index/blob/main/docs/GETTING_STARTED.md#6-run-on-a-sportwatch)).

There are no automated tests in this repo.

## Conventions

- Lite JS only: no `@kit.*` imports, no ArkUI components. Prefer `@system.*` modules.
- Clear `tick` before starting a new interval; keep the `running` guard.
- New pages must be added to `module.js[0].pages` in `config.json`; the first entry is the start page.
- Write "SportWatch" in this repo. Keep `liteWearable` in `config.json` and `lite_wearable` in the bundle name: they are identifiers.
- Write "HarmonyOS", with no suffix and in this exact casing.
- The first line of `README.md` is the catalog index note; keep it first.
- Never commit signing material (`*.p12`, `*.cer`, `*.p7b`).
- License: MIT, `Copyright (c) <year> Explore-In-HMOS`.
