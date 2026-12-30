# SortNewest

Makes the Android file picker open with the **newest files first**, so you don't have to pick *Sort by…* every time.

**[Download the latest APK](https://github.com/ysosrsss/SortNewest/releases/latest)** (arm64, Android 7.0 or newer)

<p>
  <img src="screenshots/sorted-picker.png" width="250" alt="System file picker with the newest files first">
  <img src="screenshots/settings.png" width="250" alt="SortNewest settings">
  <img src="screenshots/sort-order.png" width="250" alt="Choosing a sort order">
</p>

## What it does

When an app asks you to choose a file or a folder, SortNewest selects your sort order in the system file picker for you.

| Picker opened to… | What happens |
|---|---|
| open a file | sorted |
| choose a folder | sorted |
| save a file | left alone |

You can choose any of these orders:

- Modified: newest first (default) or oldest first
- File name: A to Z or Z to A
- Type: A to Z or Z to A
- Size: largest first or smallest first

**Tapping speed** can be set to Fast (default), Normal or Slow. Pick a slower one if sorting sometimes fails on your phone.

## Install

1. Install the APK from [Releases](https://github.com/ysosrsss/SortNewest/releases/latest). If you have dbak91's version, uninstall it first. From v2.3 it installs as a separate app, and two copies would tap the picker at the same time.
2. Open SortNewest and turn on **Picker monitoring**.
3. Tap **Open Accessibility Settings** and turn on **SortNewest — automatic sorting**.
4. Go back to the app and tap **Open Test File Picker**. The list should sort itself.

After that it works on its own. You don't need to keep the app open.

## Troubleshooting

**Android won't let me turn on the accessibility service.**
Try to turn it on once, then go to Settings → Apps → SortNewest → ⋮ → **Allow restricted settings** and try again. The option only appears after the first attempt. The author recorded a [short video](https://github.com/dbak91/SortNewest/releases/download/V1.0/Tutorial_video_restricted_settings.mp4) of it.

**The installer says the update is incompatible.**
The old version is still installed for another user or profile. Go to Settings → Apps → SortNewest → ⋮ → **Uninstall for all users**, then install again.

**Nothing gets sorted.**
Check **Last action** at the bottom of the app; it says what happened last. SortNewest only works with the system file picker, not with file managers or pickers built into other apps.

## Privacy

SortNewest needs the accessibility service to tap the sort controls for you. It looks only at the system file picker, has no internet or storage permission, and never reads, opens or changes your files.

## More

- [Technical details and building from source](SortNewest/README.md)
- [MIT License](LICENSE)

Based on [SortNewest](https://github.com/dbak91/SortNewest) by dbak91.
