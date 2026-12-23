# EasyToast Android

<p align="center">
  <b>Beautiful, animated in-app notifications for Android.</b><br/>
  Built with Kotlin · Java-friendly API · Open source
</p>

<p align="center">
  <img alt="Kotlin" src="https://img.shields.io/badge/Kotlin-2.2.21-7F52FF?logo=kotlin&logoColor=white" />
  <img alt="Min SDK" src="https://img.shields.io/badge/minSdk-23-blue" />
  <img alt="License" src="https://img.shields.io/badge/license-MIT-green" />
  <img alt="JitPack" src="https://jitpack.io/v/sabitsiddique/EasyToast.svg" />
</p>

EasyToast is a lightweight Android UI library that helps developers show polished notifications without building notification views from scratch. It runs inside the current Activity and does **not** require overlay permission.

**Author:** [Sabit Siddique](https://github.com/sabitsiddique)  
**Repository:** https://github.com/sabitsiddique/EasyToast  
**Current source version:** `1.0.0`

## Features

- Success, error, warning, info and custom notification types
- Animated entrance and exit (fade, slide and scale)
- Animated duration/progress indicator
- Top or bottom placement
- Dark and light card themes
- Custom accent color, title, message and duration
- Tap-to-dismiss and close button
- Compact snackbar-style helper
- Kotlin API with Java-callable static methods
- No third-party runtime dependency in the library
- Minimum Android API 23

## Preview

The sample app includes buttons for Success, Error, Warning, Info, Snackbar and Custom notifications. Run the `sample` configuration to preview the actual UI and animations on an emulator or Android device.

## Installation

### 1. Add JitPack repository

In your project-level `settings.gradle.kts`, add JitPack to the repositories block:

```kotlin
dependencyResolutionManagement {
    repositoriesMode.set(RepositoriesMode.FAIL_ON_PROJECT_REPOS)
    repositories {
        google()
        mavenCentral()
        maven("https://jitpack.io")
    }
}
```

### 2. Add the dependency

After the project has been pushed to GitHub and a release tag has been created, add this to your app module's `build.gradle.kts`:

```kotlin
dependencies {
    implementation("com.github.sabitsiddique:EasyToast:1.0.0")
}
```

For Groovy `build.gradle`:

```groovy
dependencies {
    implementation 'com.github.sabitsiddique:EasyToast:1.0.0'
}
```

JitPack must report a successful build for the `1.0.0` tag before consumers can resolve this coordinate. Check the repository's JitPack page for the build status.

## Usage — Kotlin

```kotlin
import io.github.sabit.easytoast.EasyToast

EasyToast.success(this, "Login successful!")
EasyToast.error(this, "Something went wrong.")
EasyToast.warning(this, "Please check your input.")
EasyToast.info(this, "A new update is available.")
```

### Custom notification

```kotlin
EasyToast.custom(this)
    .setTitle("Payment successful")
    .setMessage("Your payment has been completed.")
    .setType(EasyToast.Type.SUCCESS)
    .setPosition(EasyToast.Position.TOP)
    .setDuration(3200L)
    .setDarkTheme(true)
    .setDismissOnTap(true)
    .show()
```

### Light theme and custom accent

```kotlin
EasyToast.custom(this)
    .setTitle("Profile updated")
    .setMessage("Your changes are now saved.")
    .setType(EasyToast.Type.CUSTOM)
    .setAccentColor(android.graphics.Color.rgb(124, 92, 255))
    .setDarkTheme(false)
    .setDuration(3000L)
    .show()
```

### Snackbar-style message

```kotlin
EasyToast.snackbar(this, "Item saved")
```

## Usage — Java

The public entry points are annotated with `@JvmStatic`, so Java can call them directly:

```java
import io.github.sabit.easytoast.EasyToast;

EasyToast.success(this, "Login successful!");
EasyToast.error(this, "Something went wrong.");
EasyToast.warning(this, "Please check your input.");
EasyToast.info(this, "A new update is available.");

EasyToast.custom(this)
    .setTitle("Welcome")
    .setMessage("Thanks for trying EasyToast.")
    .setType(EasyToast.Type.SUCCESS)
    .setPosition(EasyToast.Position.TOP)
    .setDuration(3000L)
    .setDarkTheme(true)
    .show();
```

## API reference

| Method | Description |
| --- | --- |
| `success(activity, message)` | Green success notification |
| `error(activity, message)` | Red error notification |
| `warning(activity, message)` | Amber warning notification |
| `info(activity, message)` | Blue information notification |
| `custom(context)` | Creates a configurable notification builder |
| `snackbar(activity, message)` | Compact bottom snackbar-style message |
| `setTitle(value)` | Sets the title (blank hides it) |
| `setMessage(value)` | Sets the body message |
| `setType(value)` | Sets SUCCESS, ERROR, WARNING, INFO or CUSTOM |
| `setPosition(value)` | Sets TOP or BOTTOM |
| `setDuration(value)` | Sets display time in milliseconds (minimum 700 ms) |
| `setDarkTheme(value)` | Enables dark or light card appearance |
| `setAccentColor(value)` | Overrides the icon/progress accent color |
| `setDismissOnTap(value)` | Allows tapping the card to dismiss it |

## Project structure

```text
EasyToast/
├── easytoast/                 # Android library module
│   └── src/main/
│       ├── java/io/github/sabit/easytoast/EasyToast.kt
│       ├── res/layout/easytoast_view.xml
│       ├── res/drawable/      # Card and icon backgrounds
│       └── AndroidManifest.xml
├── sample/                    # Demo application
├── README.md
├── CONTRIBUTING.md
├── LICENSE
└── jitpack.yml
```

## Build from source

1. Install Android Studio and JDK 17.
2. Open this repository's root folder in Android Studio.
3. Install Android SDK Platform 36 when prompted.
4. Sync Gradle.
5. Run the `sample` app on an emulator or device.
6. Build the library with `:easytoast:assembleRelease`.

A Gradle Wrapper is not bundled in this starter archive. Before publishing, generate and commit it using a compatible Gradle installation:

```bash
gradle wrapper
```

Then test with:

```bash
./gradlew :easytoast:assembleRelease
```

On Windows, use `gradlew.bat :easytoast:assembleRelease`.

## Publish to GitHub and JitPack

1. Create a **public** GitHub repository named `EasyToast` under `sabitsiddique`.
2. Push all project files to `https://github.com/sabitsiddique/EasyToast`.
3. Confirm the Maven publication group in `easytoast/build.gradle.kts` is `com.github.sabitsiddique`.
4. Generate and commit the Gradle Wrapper.
5. Build and test the release locally.
6. Create and push the version tag:

   ```bash
   git tag 1.0.0
   git push origin 1.0.0
   ```

7. Open https://jitpack.io/#sabitsiddique/EasyToast and request the `1.0.0` build.
8. Confirm JitPack reports **Get it** / a successful build, then share the dependency coordinates above.

JitPack coordinates depend on the exact GitHub owner, repository name and tag. If you rename the repository or tag, update the dependency accordingly.

## Compatibility and behavior notes

- Call EasyToast from the main/UI thread and pass a currently active `Activity`.
- Notifications are in-app views attached to the Activity content; they are not Android system notifications.
- No `SYSTEM_ALERT_WINDOW` permission is needed.
- The library currently provides a snackbar-style presentation helper; it is not a full Material Components Snackbar implementation.
- Test on real devices and across screen sizes before using in a production release. Check rapid repeated calls, Activity lifecycle changes, accessibility and dark/light appearance.

## Contributing

Bug reports, feature requests and pull requests are welcome. Please read [CONTRIBUTING.md](CONTRIBUTING.md) before submitting changes.

## License

MIT License. See [LICENSE](LICENSE).
