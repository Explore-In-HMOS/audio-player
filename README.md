> **Note:** To access all shared projects, get information about environment setup, and view other guides, please visit [Explore-In-HMOS Index](https://github.com/Explore-In-HMOS/hmos-index).
>
> **Catalog:** See this project with related samples on the [catalog website](https://explore-in-hmos.github.io/projects/audio-player/), or [browse all samples](https://explore-in-hmos.github.io/). New here? Read the [introduction article](https://medium.com/huawei-developers/600-open-source-samples-for-building-harmonyos-apps-24bbb370caf6).

# Audio Player

This is a simple music player application demonstrating basic audio playback capabilities. The app provides Music file browsing and playback and Playback controls

# Preview

<p align="left">
  <img src="./Screenshots/1.png" width="25%">
  <img src="./Screenshots/2.png" width="25%">
</p>

# Use Cases

- Music file browsing and playback
- Playback controls

# Tech Stack

- **Languages**: ArkTS, Typescript
- **Frameworks**: HarmonyOS SDK 5.1.0(18)
- **Tools**: DevEco Studio Vers 5.1.0.842
- **Libraries**: @kit.MediaKit, @kit.AudioKit, @kit.AbilityKit

# Directory Structure

```entry/src/main/ets/
|---core
| |---services
| | |---BaseViewModel.ets # Base view model
| | |---AudioService.ets 
| |---models
| | |---SingleMenuItemModel.ets
| | |---SongModel.ets
|---entryability
| |---EntryAbility.ets
|---entrybackupability
| |---EntryBackupAbility.ets  
|---ui
| |---pages
| | |---AudioView.ets 
| | |---Home.ets 
| |---viewmodels
| | |---AudioViewViewModel.ets 
| | |---HomeViewModel.ets 
```

# Constraints and Restrictions
## Supported Devices
- Huawei Watch 5

# LICENSE

Audio Player is distributed under the terms of the MIT License.
See the [LICENSE](/LICENSE) for more information.
