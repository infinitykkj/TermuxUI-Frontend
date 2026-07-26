# Implementation Plan - Update Project for Gradle 9.6.1 and AGP 9.4.0

The project was updated to Gradle 9.6.1, which is incompatible with the current AGP 8.13.2 due to internal API removals in Gradle. This plan updates the Android Gradle Plugin (AGP), Java compatibility, and Gradle DSL to be compatible with the new versions.

## User Review Required

> [!IMPORTANT]
> - **AGP Update**: Updating AGP to `9.4.0-alpha06` (or latest available) to support Gradle 9.6.1.
> - **Java 17**: AGP 9.x requires JDK 17+ for builds. The project's Java compatibility will be bumped to Java 17.
> - **DSL Changes**: Many Gradle DSL elements like `compileSdkVersion` and `packagingOptions` are being updated to their modern equivalents (`compileSdk`, `packaging`).

## Proposed Changes

### Build Configuration

#### [MODIFY] [root build.gradle](file:///C:/xampp/htdocs/auth/termux-app/build.gradle)
- Update AGP version to `9.4.0-alpha06`.

#### [MODIFY] [app/build.gradle](file:///C:/xampp/htdocs/auth/termux-app/app/build.gradle)
- Update `compileSdkVersion` to `compileSdk`.
- Update `minSdkVersion` to `minSdk`.
- Update `targetSdkVersion` to `targetSdk`.
- Update `packagingOptions` to `packaging`.
- Update `compileOptions` and `kotlinOptions` (if any) to Java 17.
- Update `coreLibraryDesugaring` to a version compatible with Java 17 (e.g., `2.1.4`).
- Refactor `applicationVariants` usage to be compatible with AGP 9.x.

#### [MODIFY] [terminal-emulator/build.gradle](file:///C:/xampp/htdocs/auth/termux-app/terminal-emulator/build.gradle)
- Update to modern DSL (`compileSdk`, `minSdk`, `targetSdk`, `packaging`).
- Update Java compatibility to Java 17.

#### [MODIFY] [terminal-view/build.gradle](file:///C:/xampp/htdocs/auth/termux-app/terminal-view/build.gradle)
- Update to modern DSL.
- Update Java compatibility to Java 17.

#### [MODIFY] [termux-shared/build.gradle](file:///C:/xampp/htdocs/auth/termux-app/termux-shared/build.gradle)
- Update to modern DSL.
- Update Java compatibility to Java 17.
- Update `coreLibraryDesugaring`.

## Verification Plan

### Automated Tests
- Run `gradlew help` to verify configuration success.
- Run `gradlew :app:assembleDebug` to verify the build.
- Run unit tests: `gradlew test`.

### Manual Verification
- Verify the generated APK names (as the variant output renaming logic might need adjustment).
