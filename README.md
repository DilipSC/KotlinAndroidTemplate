# Kotlin Android Template

A lightweight Kotlin + Gradle + Android starter project configured for editing in VS Code or any text editor. This template includes Material Components, ViewBinding, and all necessary configurations to get started quickly.

## Prerequisites

Before you begin, ensure you have the following installed:

### 1. Java Development Kit (JDK)
- **Required**: Java 11 or later (JDK 17 is recommended)
- **How to install**:
  - **Windows**: Download from [Oracle](https://www.oracle.com/java/technologies/downloads/) or [Adoptium](https://adoptium.net/)
  - **macOS**: `brew install openjdk@17` or download from Oracle
  - **Linux**: `sudo apt install openjdk-17-jdk` (Ubuntu/Debian) or `sudo yum install java-17-openjdk-devel` (RHEL/CentOS)
- **Verify installation**:
  ```bash
  java -version
  javac -version
  ```
- **Set JAVA_HOME** (if not automatically set):
  - **Windows**: Add `JAVA_HOME` environment variable pointing to your JDK installation (e.g., `C:\Program Files\Java\jdk-17`)
  - **macOS/Linux**: Add to `~/.bashrc` or `~/.zshrc`: `export JAVA_HOME=$(/usr/libexec/java_home)` or manually set path

### 2. Android SDK
- **Required**: Android SDK with Platform 34 and Build Tools
- **How to install**:
  - **Option A**: Install [Android Studio](https://developer.android.com/studio) (easiest way)
    - Android Studio will install SDK automatically
    - Default location:
      - **Windows**: `C:\Users\<username>\AppData\Local\Android\Sdk`
      - **macOS**: `~/Library/Android/sdk`
      - **Linux**: `~/Android/Sdk`
  - **Option B**: Install via [Command Line Tools](https://developer.android.com/studio#command-tools)
    ```bash
    # Download command line tools and extract
    # Then run:
    sdkmanager "platforms;android-34" "build-tools;34.0.0"
    ```
- **Set ANDROID_HOME**:
  - **Windows**: Add environment variable `ANDROID_HOME` pointing to your SDK path
  - **macOS/Linux**: Add to `~/.bashrc` or `~/.zshrc`:
    ```bash
    export ANDROID_HOME=$HOME/Library/Android/sdk  # macOS
    # or
    export ANDROID_HOME=$HOME/Android/Sdk  # Linux
    export PATH=$PATH:$ANDROID_HOME/platform-tools
    export PATH=$PATH:$ANDROID_HOME/tools
    ```

### 3. ADB (Android Debug Bridge)
- **Usually comes with Android SDK** under `platform-tools`
- **Verify**: `adb version` should show version info
- If not found, install via Android SDK Manager or download platform-tools

## Setup Instructions

### Step 1: Clone or Download the Project

```bash
git clone <repository-url>
cd KotlinAndroidTemplate
```

Or download and extract the ZIP file.

### Step 2: Configure Android SDK Path

The project needs to know where your Android SDK is located.

1. **Check if `local.properties` exists** in the project root
2. **If it doesn't exist, create it**:
   ```bash
   # Windows
   echo sdk.dir=C\:\\Users\\YourUsername\\AppData\\Local\\Android\\Sdk > local.properties
   
   # macOS/Linux
   echo sdk.dir=$HOME/Library/Android/sdk > local.properties
   ```

3. **Or manually create `local.properties`** with:
   ```
   sdk.dir=C:\\Users\\YourUsername\\AppData\\Local\\Android\\Sdk
   ```
   (Update the path to match your Android SDK location)

### Step 3: Verify Gradle Wrapper

The project uses Gradle Wrapper (Gradle 9.2.0), so no global Gradle installation is needed.

**First time setup** (if needed):
```bash
# Make gradlew executable (macOS/Linux)
chmod +x gradlew

# Windows users should use gradlew.bat
```

### Step 4: (Optional) Customize Package Name

If you want to change the package name from `com.example.template`:

1. **Update `app/build.gradle.kts`**:
   ```kotlin
   namespace = "com.yourcompany.yourapp"
   applicationId = "com.yourcompany.yourapp"
   ```

2. **Update package declarations** in Kotlin files:
   ```kotlin
   package com.yourcompany.yourapp
   ```

3. **Move source files** to match new package structure:
   ```bash
   # From
   app/src/main/java/com/example/template/
   # To
   app/src/main/java/com/yourcompany/yourapp/
   ```

**Tip**: Android Studio or IntelliJ IDEA can refactor package names automatically.

## How to Build and Run

### Build the Debug APK

```bash
# On Windows
gradlew.bat assembleDebug

# On macOS/Linux
./gradlew assembleDebug
```

**Output**: APK will be generated at `app/build/outputs/apk/debug/app-debug.apk`

### Build a Release APK (Optional)

For release builds, you'll need to configure signing. See Android documentation for details.

```bash
./gradlew assembleRelease
```

### Clean Build

If you encounter build issues:

```bash
./gradlew clean
./gradlew assembleDebug
```

### Install on Device/Emulator

1. **Connect device via USB** and enable USB debugging, or start an Android emulator

2. **Verify device is connected**:
   ```bash
   adb devices
   ```
   Should show your device/emulator listed

3. **Install the APK**:
   ```bash
   adb install -r app/build/outputs/apk/debug/app-debug.apk
   ```
   
   The `-r` flag reinstalls/replaces if the app already exists.

4. **Launch the app** on your device or emulator

### Run on Device Directly (Alternative)

You can also install and run in one step:

```bash
# Install and launch
adb install -r app/build/outputs/apk/debug/app-debug.apk
adb shell am start -n com.example.template/.MainActivity
```

## Running in Android Studio / IntelliJ IDEA

1. **Open the project**:
   - File → Open → Select the project folder
   
2. **Sync Gradle**:
   - Android Studio will automatically sync, or click "Sync Now" if prompted
   
3. **Run the app**:
   - Click the green "Run" button (▶️)
   - Or press `Shift + F10` (Windows/Linux) / `Control + R` (macOS)
   - Select your device/emulator when prompted

## Troubleshooting

### Build Fails: "SDK location not found"
- **Solution**: Create/update `local.properties` with correct `sdk.dir` path (see Step 2)

### Build Fails: "JAVA_HOME not set"
- **Solution**: Set JAVA_HOME environment variable to your JDK installation path

### Build Fails: "Configuration cache error"
- **Solution**: Configuration cache is disabled in this project. If you see errors, check `gradle.properties` - `org.gradle.configuration-cache=false`

### App Crashes on Launch
- **Check**: Ensure all layout files have `layout_width` and `layout_height` attributes
- **Check**: Verify theme resources exist (`app/src/main/res/values/themes.xml`)
- **Check logs**: Use `adb logcat` to see crash details

### "adb: command not found"
- **Solution**: Add Android SDK `platform-tools` to your PATH (see Prerequisites section)

### Gradle Sync Fails
- **Solution**: Check internet connection (Gradle downloads dependencies)
- **Solution**: Check proxy settings if behind corporate firewall
- **Solution**: Clear Gradle cache: `./gradlew clean --refresh-dependencies`

### Build is Slow
- **Solution**: Enable Gradle daemon (usually enabled by default)
- **Solution**: Increase Gradle memory in `gradle.properties`:
  ```
  org.gradle.jvmargs=-Xmx2048m -Dfile.encoding=UTF-8
  ```

## Project Structure

```
KotlinAndroidTemplate/
├── app/
│   ├── build.gradle.kts          # App-level Gradle build file
│   └── src/
│       └── main/
│           ├── AndroidManifest.xml    # App manifest
│           ├── java/
│           │   └── com/example/template/
│           │       └── MainActivity.kt  # Main activity code
│           └── res/
│               ├── layout/
│               │   └── activity_main.xml    # UI layout
│               └── values/
│                   ├── colors.xml           # Color definitions
│                   ├── strings.xml           # String resources
│                   └── themes.xml            # Theme definitions
├── gradle/
│   ├── libs.versions.toml        # Dependency version catalog
│   └── wrapper/
│       └── gradle-wrapper.properties  # Gradle wrapper config
├── build.gradle.kts               # Project-level Gradle build file
├── settings.gradle.kts            # Gradle settings
├── gradle.properties              # Gradle properties
├── local.properties               # Local SDK path (gitignored)
└── README.md                      # This file
```

## Features

- **Kotlin** - Modern Kotlin language support
- **Material Components** - Google's Material Design components
- **ViewBinding** - Type-safe view binding (enabled in build config)
- **AndroidX** - Modern Android support libraries
- **Gradle Kotlin DSL** - Build configuration using Kotlin
- **Min SDK 24** - Supports Android 7.0 (Nougat) and above
- **Target SDK 34** - Targets latest Android version

## Project Details

- **Compile SDK**: 34
- **Min SDK**: 24
- **Target SDK**: 34
- **Gradle Version**: 9.2.0
- **Kotlin Version**: (Defined in libs.versions.toml)
- **Java Version**: 17

## Tips

- **Use the Gradle wrapper** (`./gradlew`) so builds are reproducible across machines
- **Keep your Android SDK and build-tools up to date** to avoid compatibility issues
- **Enable USB debugging** on your device to install and test apps easily
- **Use `adb logcat`** to view real-time logs when debugging app crashes
- **Clean build** when you encounter strange build errors: `./gradlew clean`

## Contributing

Small improvements, bug fixes, and documentation updates are welcome. Open a PR against this repository.

## License

This template is provided under the MIT license. See `LICENSE` if included in the repo.