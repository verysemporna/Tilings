<img src="./icon.png" width="96" alt="Tilings launcher icon">

# Tilings

An Android home screen built around resizable glass tiles. Pin your apps beside a world clock, a countdown or a live network meter. Swipe left for the app wheel or right for settings.

**Android 8.0+** · `launcher.tilings`

## Make it your home screen

1. Open [Releases](https://github.com/verysemporna/Tilings/releases) and choose **Tilings v1**.
2. Install the APK under **Assets** and select **Tilings** as Android’s default Home app.
3. Swipe right and choose **Edit tiles → + Tile**. Pick an information tile and tap **Done** to save your layout.

## Tune the glass

Adjust brightness and transparency separately, then choose a tint. **Manual** gives you control over hue, saturation and lightness. **Auto** follows your wallpaper’s hue while keeping your saturation and lightness settings. It needs Android 8.1 or later and stays neutral if Android supplies no wallpaper color.

## Control playback

Tap the track title to open the active player. Under **Settings → Default player**, choose which app opens when nothing is playing. **Song title access** is optional and requires Android’s notification access permission.

## Build from source

Extract the Tilings source ZIP from Releases and follow `README.txt`. The build uses JDK 21, Android SDK 34 and Eclipse ECJ. Sign local builds with your own key. Font licenses are included in the assets directory.

## Contributors

- **[Verysemporna](https://github.com/verysemporna)** — Designed the launcher, directed the visual style and tested Tilings on Android.
- **ChatGPT (OpenAI)** — Implemented the tile layout, radial menus, media controls and wallpaper tinting.
