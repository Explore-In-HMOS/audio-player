# Audio Player

Smart wearable (HarmonyOS watch) music player for four bundled audio files. The Home page lists the songs in an `ArcList`; tapping one sets it as current and opens the player page, which shows title, author, elapsed and total time, and previous, play/pause and next buttons with a short haptic tap. Playback uses `AVPlayer` on raw file descriptors and pauses on audio interrupts or when the output device goes away. Part of the [Explore-In-HMOS sample catalog](https://github.com/Explore-In-HMOS/hmos-index).

## Project

| | |
|---|---|
| Platform | Smart wearable (HarmonyOS watch), `deviceTypes: ["wearable"]` |
| Language | ArkTS with ArkUI, Stage model, state management V2 (`@ObservedV2`, `@Trace`), `Navigation` with a `pageMap` builder |
| SDK | HarmonyOS 5.0.0(12), compatible (`build-profile.json5`); `modelVersion` 6.0.0 |
| Kits | Media Kit (`media.AVPlayer`), Audio Kit (stream usage, interrupt and device change events), Sensor Service Kit (`vibrator`), ArkUI (`ArcList`), Ability Kit |
| Permissions | `ohos.permission.VIBRATE` |
| Bundle name | `com.hmosdemos.wearable.audio_player` |
| Tested on | Huawei Watch 5 |

## Layout

| Path | Role |
|---|---|
| `entry/src/main/ets/ui/pages/Home.ets` | Song list (`ArcList`), `Navigation` host; pushes `AudioView` |
| `entry/src/main/ets/ui/pages/AudioView.ets` | Player screen: progress, time, transport buttons |
| `entry/src/main/ets/ui/viewmodels/` | `HomeViewModel`, `AudioViewViewModel`: start, pause, next, previous |
| `entry/src/main/ets/core/services/AudioService.ets` | Singleton around `AVPlayer`: state machine on `stateChange`, `timeUpdate`, `durationUpdate`, volume, haptics |
| `entry/src/main/ets/core/services/BaseViewModel.ets` | Hard-coded `songList` (name, author, raw file name) |
| `entry/src/main/ets/core/services/GlobalContext.ets` | Holds the `UIAbilityContext` saved in `EntryAbility`, used for `resourceManager.getRawFd` |
| `entry/src/main/resources/rawfile/` | `Delacey.flac`, `happy.mp3`, `house.mp3`, `space.mp3`; `lrcfiles/DreamItPossible.lrc` is not read by the code |

## How playback works

- `playEmbeddedMp3(file)` creates a new `AVPlayer`, sets `fdSrc` from the raw file; `initialized` sets `STREAM_USAGE_MUSIC` and calls `prepare()`, `prepared` applies the volume and plays, `completed` stops, `stopped` resets, `idle` releases.
- Next and previous call `release()` (reset) on the current player before creating the next one.
- Each view model builds its own `songList` from `BaseViewModel`, so song objects are not shared between pages; `indexOf(currentSong)` depends on that.
- Adding a song: put the file in `rawfile/` and add a `SongModel` to `BaseViewModel.songList`.

## Build and run

1. Open the repository root in DevEco Studio 5.1 or later; the first sync runs `ohpm install`.
2. Signing: `signingConfigs` in `build-profile.json5` is empty on purpose. Use File > Project Structure > Signing Configs > Automatically generate signature.
3. Build: Build > Build Hap(s), or `hvigorw assembleHap --mode module -p product=default`.
4. Run on a watch or the emulator. Device setup: [Run on a Smart Wearable](https://github.com/Explore-In-HMOS/hmos-index/blob/main/docs/GETTING_STARTED.md#5-run-on-a-smart-wearable).

## Conventions

- Audio files are large (the FLAC is about 22 MB); keep new samples small.
- Write "HarmonyOS", never "HarmonyOS NEXT" or "Harmony OS".
- The first line of `README.md` is the catalog index note; keep it first.
- Never commit signing material (`*.p12`, `*.cer`, `*.p7b`).
- License: MIT, `Copyright (c) <year> Explore-In-HMOS`.
