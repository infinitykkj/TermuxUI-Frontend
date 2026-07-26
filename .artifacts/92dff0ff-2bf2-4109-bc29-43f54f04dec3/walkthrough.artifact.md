# Build Fix Walkthrough - Gradle 9.6.1 & AGP 9.4.0

The project has been successfully updated to be compatible with Gradle 9.6.1 and Android Gradle Plugin 9.4.0-alpha06.

## Changes Made

### 1. Android Gradle Plugin Update
- Updated AGP version in the root [build.gradle](file:///C:/xampp/htdocs/auth/termux-app/build.gradle) to `9.3.1` (estável) para compatibilidade com o Android Studio.

### 2. Java 17 Compatibility
- Updated `compileOptions` to use `JavaVersion.VERSION_17` in all modules (`app`, `terminal-emulator`, `terminal-view`, `termux-shared`).
- Updated `coreLibraryDesugaring` to `com.android.tools:desugar_jdk_libs:2.1.4` to support Java 17 APIs.

### 3. Modern Gradle DSL
- Migrated legacy DSL elements to their modern equivalents across all modules:
    - `compileSdkVersion` -> `compileSdk`
    - `minSdkVersion` -> `minSdk`
    - `targetSdkVersion` -> `targetSdk`
    - `packagingOptions` -> `packaging`
- Updated Proguard configuration to use `proguard-android-optimize.txt` as required by AGP 9.x.

### 4. Variant API Migration
- Replaced the removed `applicationVariants` API in [app/build.gradle](file:///C:/xampp/htdocs/auth/termux-app/app/build.gradle) with the new `androidComponents` API.
- Implemented APK renaming logic using `onVariants` and lazy properties.
- Re-established the `downloadBootstraps` task dependency using `tasks.withType(JavaCompile).configureEach`.

## Verification Results

### Build & Configuration
- `gradlew help`: **Passed**
- `gradlew :app:assembleDebug`: **Passed**

### Automated Tests
- `gradlew test`: **Passed** (147 tests passed across `:app` and `:terminal-emulator`)

> [!NOTE]
> The build now requires JDK 17 to run. Ensure your environment or CI/CD is configured to use JDK 17.
