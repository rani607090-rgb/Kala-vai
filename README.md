# Kala-vai (Kala Browser)

An Android browser project built with Kotlin, Gradle, and WebView, featuring custom audio/mic handling, extension support, and local data storage.

## Project Structure
- **Browser Core (`app/src/main/java/com/example/browser/`)**: `MainActivity.kt`, `KalaWebViewManager.kt`, `AudioRoutingManager.kt`, `SharedMicCaptureEngine.kt`, `UrlUtils.kt`
- **Data & Preferences (`app/src/main/java/com/example/data/`)**: `KalaRepository.kt`, Room database (`KalaDatabase.kt`, `KalaDao.kt`, `KalaEntities.kt`), and `KalaPreferences.kt`
- **Extensions (`app/src/main/java/com/example/extensions/`)**: `ExtensionInstaller.kt` and `ExtensionRuntimeBridge.kt`
- **UI & Theme (`app/src/main/java/com/example/ui/`)**: `KalaBrowserApp.kt`, `KalaViewModel.kt`, custom UI components, and theme files
- **Tests (`app/src/test/`, `app/src/androidTest/`)**: Unit, Robolectric, and instrumented tests

## Setup & Build
1. Open the project in **Android Studio**.
2. Sync Gradle dependencies (`build.gradle.kts`, `settings.gradle.kts`, `gradle/libs.versions.toml`).
3. Configure environment variables based on `.env.example` if needed, then build and run on an emulator or device.

## Note
Before uploading a ZIP to GitHub, it is usually cleaner to extract the files and push the project folder directly so GitHub can track individual code changes and ignore build/temporary files via `.gitignore`.
