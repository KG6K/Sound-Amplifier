# Sound Amplifier

An open-source, copylefted Sound Amplifier for Android.

## Features

- **Boost Amplification Slider**: Adjusts target gain from `0%` to `100%` (up to `+60 dB`) using Android's built-in `LoudnessEnhancer` audio effect API, paired with a separate System Media Volume slider.
- **Quick Turn On / Turn Off**: Toggle amplification from the app header while remembering the last used boost percentage.
- **Foreground Service**: Runs as an Android `mediaPlayback` foreground service applying `LoudnessEnhancer` to global audio session `0` and media player audio sessions. Actual loudness gain and app compatibility depend on the device's audio hardware and Android implementation.
- **Quick Settings Tile** (Android 7.0+): Toggles amplification directly from Quick Settings on Android 12+ (falling back to opening the app if restricted by the OS), opens the app on Android 7.0–11, and shows the active boost level in the tile subtitle on Android 10+.
- **Visual High-Boost Warning**: Highlights the boost indicator in red above `60%` alongside an on-screen warning. High amplification can cause distortion and may damage speakers or hearing—use at your own risk.
- **Android Compatibility**: Supports Android 6.0 Marshmallow (`minSdk = 23`) through Android 15 (`targetSdk = 35`).

## Building from Source

### Prerequisites
- **JDK 17**
- **Android SDK** (API 35 / Android 15 platform and build tools)

### Command Line (Gradle)
1. Clone the repository:
   ```bash
   git clone https://github.com/KG6K/Sound-Amplifier.git
   cd Sound-Amplifier
   ```
2. Build a debug APK:
   ```bash
   ./gradlew assembleDebug
   ```
   Output: `app/build/outputs/apk/debug/app-debug.apk`
3. Build a release APK (with R8 minification and resource shrinking):
   ```bash
   ./gradlew assembleRelease
   ```
   Output: `app/build/outputs/apk/release/app-release.apk`

   *(On Windows, use `gradlew.bat` instead of `./gradlew`. To sign a release build with your own keystore, replace `keystore/release.jks` and set `KEYSTORE_PASSWORD`, `KEY_ALIAS`, and `KEY_PASSWORD`.)*

### Android Studio
Open the cloned `Sound-Amplifier` folder in Android Studio, let Gradle sync finish, and run the `app` configuration on a device or emulator.

## Built With

This app was built using Google AI Studio.

## License

Sound Amplifier is licensed under the [GNU General Public License v3.0](LICENSE) (GPL-3.0).
