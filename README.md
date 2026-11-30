# MacroHUD

Kotlin Android floating HUD sample project (`com.example.macrohud`).

## Build without Android Studio
1. Create a GitHub repository and upload this project.
2. Push to `main` (or use Actions → Android CI → Run workflow).
3. Download `MacroHUD-debug` from the workflow run's Artifacts section.
4. Publishing a GitHub Release also builds and attaches Debug and unsigned Release APKs.

The workflow provisions Gradle 8.4 and JDK 17. `gradlew` is a small bootstrap placeholder; CI uses the provisioned `gradle` executable directly. For local builds, install Gradle 8.4 and run `gradle assembleDebug`.

## Device setup
- Install and start Shizuku using its supported setup method.
- Open MacroHUD and grant Shizuku permission.
- Grant Display over other apps.
- Start MacroHUD Overlay.

## Important engineering limitations
This is a buildable starter implementation, **not a verified production-grade game-touch automation engine**.

- The overlay's own touchable window receives touches within its bounds. Android does not provide a universal pass-through mechanism that lets the same pointer stream both manipulate an overlay control and continue unchanged into a game.
- The Shizuku `input swipe` shell command is a single-pointer gesture approximation. It does not expose a persistent multi-pointer stream, true live finger tracking, or guaranteed concurrent joystick + fire touch. The current sample intentionally does not claim those features.
- `moveHold()` is a placeholder because repeatedly restarting shell gestures can cause pointer cancellation, jitter, and input conflicts.
- Game compatibility, anti-cheat policy, OEM behavior (MIUI/HyperOS), and Shizuku shell permissions must be tested on the target device. Use only where permitted by the game.
- Release APK is unsigned. Configure signing secrets and a signing Gradle task before distribution.
- `specialUse` foreground-service classification is subject to Android/Google Play review and is not a guarantee of Play Store approval.

## Current controls
- Dashboard shows Shizuku binder, Shizuku permission, and overlay permission.
- Main HUD control can be positioned while unlocked; locked mode starts a long `input swipe` approximation and runs locked sequence taps on release.
- Sequence buttons can be moved while unlocked and toggled by a stationary 4.5-second hold.
- Timing dialog stores per-button delay values and supports up to four buttons.
