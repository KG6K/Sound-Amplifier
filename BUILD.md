# Building Sound Amplifier from Source

This guide covers building **Sound Amplifier** (`io.github.kg6k.soundamplifier`) across **Termux (native ARM64)**, **Linux**, **Windows**, and **Android Studio**, plus custom release signing and troubleshooting.

For a quick summary, see the [README](README.md#building-from-source).

---

## Contents

- [Common Requirements & Outputs](#common-requirements--outputs)
- [Termux (Native ARM64 on Android)](#termux-native-arm64-on-android)
- [Linux (Ubuntu / Debian & Arch Linux)](#linux-ubuntu--debian--arch-linux)
- [Windows (PowerShell & Command Prompt)](#windows-powershell--command-prompt)
- [Android Studio](#android-studio)
- [Custom Release Signing](#custom-release-signing)
- [Troubleshooting](#troubleshooting)

---

## Common Requirements & Outputs

| Component | Version / Detail |
| --- | --- |
| **JDK** | **JDK 17** |
| **Gradle** | **8.9** (bundled via `./gradlew` / `gradlew.bat`) |
| **Android Gradle Plugin** | **8.7.1** (Kotlin **2.0.21**) |
| **Compile / Target SDK** | **API 35** (`platforms;android-35`) |
| **Build Tools** | **35.0.0** (`build-tools;35.0.0`) |
| **Minimum SDK** | **API 23** (Android 6.0 Marshmallow) |

### APK Output Locations

- **Debug APK**: `app/build/outputs/apk/debug/app-debug.apk`
- **Release APK** (R8 minification + resource shrinking enabled): `app/build/outputs/apk/release/app-release.apk`

> **Note**: Make sure you have the repository cloned before running any Gradle command:
> ```bash
> git clone https://github.com/KG6K/Sound-Amplifier.git
> cd Sound-Amplifier
> ```

---

## Termux (Native ARM64 on Android)

On ARM64 Android devices, the Android Gradle Plugin (AGP) downloads an `x86_64` `aapt2` binary by default, which fails with an `Exec format error` in Termux. The steps below install Termux's native ARM64 `aapt2` package and pass it via `android.aapt2FromMavenOverride` **without modifying the repository's tracked files**.

### 1. Install Required Packages

```bash
pkg update && pkg upgrade -y
pkg install -y openjdk-17 git wget unzip aapt2
```

### 2. Install Android Command-Line Tools

Download the latest **Command line tools only (Linux)** zip URL from the [Android Developer website](https://developer.android.com/studio#command-line-tools-only), then unpack it under `$HOME/android-sdk/cmdline-tools/latest`:

```bash
mkdir -p "$HOME/android-sdk/cmdline-tools"
cd "$HOME/android-sdk/cmdline-tools"

# Replace the URL below with the latest Linux commandlinetools link from developer.android.com
wget https://dl.google.com/android/repository/commandlinetools-linux-<version>_latest.zip -O cmdline-tools.zip
unzip cmdline-tools.zip
mv cmdline-tools latest
rm cmdline-tools.zip
```

*(The `cmdline-tools/latest` directory nesting is required by `sdkmanager`.)*

### 3. Configure Environment Variables

Add these lines to `~/.bashrc` (or `~/.zshrc` if you use Zsh):

```bash
export JAVA_HOME="$PREFIX/lib/jvm/java-17-openjdk"
export ANDROID_HOME="$HOME/android-sdk"
export PATH="$JAVA_HOME/bin:$ANDROID_HOME/cmdline-tools/latest/bin:$PATH"
```

Reload your shell and verify:

```bash
source ~/.bashrc
java -version
```

### 4. Accept Licenses and Install SDK Platform 35

```bash
yes | sdkmanager --licenses
sdkmanager "platforms;android-35" "build-tools;35.0.0"
```

### 5. Override `aapt2` (Non-Destructive)

Choose **one** of these two options so your git working tree stays clean:

- **Option A — Per-command flag** (shown in Step 6 below): pass `-Pandroid.aapt2FromMavenOverride="$PREFIX/bin/aapt2"`.
- **Option B — User-level Gradle config** (applies to all projects on this device):
  ```bash
  mkdir -p "$HOME/.gradle"
  echo "android.aapt2FromMavenOverride=$PREFIX/bin/aapt2" >> "$HOME/.gradle/gradle.properties"
  ```

### 6. Build the APK

Clone the repo and run Gradle:

```bash
cd ~
git clone https://github.com/KG6K/Sound-Amplifier.git
cd Sound-Amplifier
chmod +x gradlew

# Debug APK
./gradlew assembleDebug \
  -Pandroid.aapt2FromMavenOverride="$PREFIX/bin/aapt2" \
  --no-daemon

# Release APK (R8 minified & shrunk)
./gradlew assembleRelease \
  -Pandroid.aapt2FromMavenOverride="$PREFIX/bin/aapt2" \
  --no-daemon
```

> **Tip for devices with limited RAM (4–6 GB)**: Lower Gradle's JVM heap and disable the daemon to avoid out-of-memory kills:
> ```bash
> ./gradlew assembleDebug \
>   -Pandroid.aapt2FromMavenOverride="$PREFIX/bin/aapt2" \
>   --no-daemon \
>   -Dorg.gradle.jvmargs="-Xmx1536m -Dfile.encoding=UTF-8"
> ```

*(If you already added the override to `~/.gradle/gradle.properties` in Option B, you can omit `-Pandroid.aapt2FromMavenOverride=...`.)*

### 7. Export the APK to Downloads

```bash
termux-setup-storage
cp app/build/outputs/apk/debug/app-debug.apk "$HOME/storage/downloads/"
# Or for release:
# cp app/build/outputs/apk/release/app-release.apk "$HOME/storage/downloads/"
```

You can then install the APK from your device's file manager.

---

## Linux (Ubuntu / Debian & Arch Linux)

### 1. Install JDK 17 and Utilities

- **Ubuntu / Debian**:
  ```bash
  sudo apt update
  sudo apt install -y openjdk-17-jdk git wget unzip
  ```
- **Arch Linux**:
  ```bash
  sudo pacman -Syu --needed jdk17-openjdk git wget unzip
  ```

### 2. Install Android SDK Command-Line Tools

If you already have Android Studio installed, skip this step and point `ANDROID_HOME` to `$HOME/Android/Sdk`.

For a headless command-line setup:

```bash
mkdir -p "$HOME/android-sdk/cmdline-tools"
cd "$HOME/android-sdk/cmdline-tools"

# Replace the URL below with the latest Linux commandlinetools link from developer.android.com
wget https://dl.google.com/android/repository/commandlinetools-linux-<version>_latest.zip -O cmdline-tools.zip
unzip cmdline-tools.zip
mv cmdline-tools latest
rm cmdline-tools.zip
```

Add to `~/.bashrc` (or `~/.zshrc`):

```bash
export ANDROID_HOME="$HOME/android-sdk"
export PATH="$ANDROID_HOME/cmdline-tools/latest/bin:$ANDROID_HOME/platform-tools:$PATH"
```

Reload and install API 35:

```bash
source ~/.bashrc
yes | sdkmanager --licenses
sdkmanager "platforms;android-35" "build-tools;35.0.0" "platform-tools"
```

### 3. Build the APK

```bash
git clone https://github.com/KG6K/Sound-Amplifier.git
cd Sound-Amplifier
chmod +x gradlew

# Debug APK
./gradlew assembleDebug

# Release APK (R8 minified & shrunk)
./gradlew assembleRelease
```

---

## Windows (PowerShell & Command Prompt)

### 1. Install JDK 17

Install **Eclipse Temurin JDK 17** via `winget` (or download from [Adoptium](https://adoptium.net/)):

```powershell
winget install EclipseAdoptium.Temurin.17.JDK
```

Verify in a **new** terminal:

```powershell
java -version
```

### 2. Install Android SDK Command-Line Tools

If you already have Android Studio installed, skip this step and set `ANDROID_HOME` to `%LOCALAPPDATA%\Android\Sdk`.

Otherwise:

1. Download **Command line tools only (Windows)** from the [Android Developer website](https://developer.android.com/studio#command-line-tools-only).
2. Extract the archive so `sdkmanager.bat` is located at:
   `C:\Android\Sdk\cmdline-tools\latest\bin\sdkmanager.bat`
3. Set environment variables (for the current PowerShell session, or permanently in **System Properties → Environment Variables**):
   ```powershell
   $env:ANDROID_HOME = "C:\Android\Sdk"
   $env:Path += ";$env:ANDROID_HOME\cmdline-tools\latest\bin;$env:ANDROID_HOME\platform-tools"
   ```
4. Accept licenses and install API 35:
   ```powershell
   sdkmanager.bat --licenses
   sdkmanager.bat "platforms;android-35" "build-tools;35.0.0" "platform-tools"
   ```

### 3. Build the APK

- **PowerShell**:
  ```powershell
  git clone https://github.com/KG6K/Sound-Amplifier.git
  cd Sound-Amplifier

  # Debug APK
  .\gradlew.bat assembleDebug

  # Release APK (R8 minified & shrunk)
  .\gradlew.bat assembleRelease
  ```
- **Command Prompt (`cmd.exe`)**:
  ```bat
  git clone https://github.com/KG6K/Sound-Amplifier.git
  cd Sound-Amplifier

  gradlew.bat assembleDebug
  gradlew.bat assembleRelease
  ```

---

## Android Studio

1. Clone the repository (or open the downloaded folder):
   ```bash
   git clone https://github.com/KG6K/Sound-Amplifier.git
   ```
2. In Android Studio, select **Open** and choose the `Sound-Amplifier` folder.
3. Verify the Gradle JDK is set to **17**:
   - **Settings / Preferences → Build, Execution, Deployment → Build Tools → Gradle → Gradle JDK → JDK 17**.
4. Let Gradle sync finish (Android Studio will automatically prompt you to install SDK Platform 35 if missing).
5. Run or build:
   - Click **Run** to install and launch on a connected device or emulator.
   - Or go to **Build → Build Bundle(s) / APK(s) → Build APK(s)** to generate a debug APK.

---

## Custom Release Signing

`app/build.gradle.kts` configures release builds to sign with `keystore/release.jks` using these optional environment variables:

| Environment Variable | Purpose |
| --- | --- |
| `KEYSTORE_PASSWORD` | Password for the keystore file |
| `KEY_ALIAS` | Alias of the signing key inside the keystore |
| `KEY_PASSWORD` | Password for the signing key |

To sign a release build with **your own key**:

1. Generate a new keystore (do **not** commit personal production keys to a public repository):
   ```bash
   keytool -genkeypair -v \
     -keystore my-release.jks \
     -alias myalias \
     -keyalg RSA -keysize 2048 -validity 10000
   ```
2. Replace `keystore/release.jks` with your keystore file.
3. Export the credentials and run `assembleRelease`:
   - **Linux / Termux**:
     ```bash
     export KEYSTORE_PASSWORD="your-store-password"
     export KEY_ALIAS="myalias"
     export KEY_PASSWORD="your-key-password"
     ./gradlew assembleRelease
     ```
   - **Windows (PowerShell)**:
     ```powershell
     $env:KEYSTORE_PASSWORD = "your-store-password"
     $env:KEY_ALIAS = "myalias"
     $env:KEY_PASSWORD = "your-key-password"
     .\gradlew.bat assembleRelease
     ```

*(Note: Android only allows in-place upgrades between APKs signed with the same certificate. If you install a build signed with a different key, uninstall the previous version first.)*

---

## Troubleshooting

| Error | Cause | Fix |
| --- | --- | --- |
| `AAPT2 ... Daemon startup failed` or `Exec format error` (Termux) | AGP fetched an `x86_64` `aapt2` binary on ARM64 | Install `pkg install aapt2` and pass `-Pandroid.aapt2FromMavenOverride="$PREFIX/bin/aapt2"` (or add it to `~/.gradle/gradle.properties`). |
| `SDK location not found` | `ANDROID_HOME` is unset or `local.properties` is missing | Export `ANDROID_HOME` pointing to your SDK directory, or create an untracked `local.properties` file containing `sdk.dir=/path/to/android-sdk`. |
| `Unsupported class file major version` or JVM version error | Gradle is running with a JDK other than 17 | Verify `java -version` reports **17** and confirm `JAVA_HOME` points to your JDK 17 installation. |
| `Process killed` / `OutOfMemoryError` (Termux or low-RAM machines) | Gradle daemon + default `-Xmx2048m` exceeds available RAM | Re-run with `--no-daemon -Dorg.gradle.jvmargs="-Xmx1536m -Dfile.encoding=UTF-8"`. |
| `Permission denied: ./gradlew` | Execute bit missing on `gradlew` | Run `chmod +x gradlew` in the repository root. |
| `App not installed` / signature conflict | Existing app on device was signed with a different key | Uninstall the previous Sound Amplifier installation before installing a locally signed build. |
