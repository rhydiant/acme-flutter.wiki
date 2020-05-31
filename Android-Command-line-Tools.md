## Working with Android Emulators

Add `[ANDROID_SDK_PATH]/sdk/emulator` to your `$PATH`.

List available emulators

    emulator -list-avds

Run an emulator

    emulator @[EMULATOR_NAME]

Drag an APK onto the emulator to install an app.

## Working with Android Devices

### Setting up a new device

Enable developer options

1. on the Android device, go to Settings, scroll to bottom and tap "About phone"
2. tap the "Build number" 7 times to enable "Developer options"

Enable USB debugging

1. on the Android device, go to Settings, "Developer Options"
2. turn on "USB debugging".

### Install an APK on a (USB) connected device

Add `[ANDROID_SDK_PATH]/sdk/platform-tools` to your `$PATH`.

Connect the device via USB, then `adb devices` to verify the connected device.

Install an APK with

    adb install [PATH_TO_APK]

### Gotchyas

Ensure your APK is built for the target device architecture

- `armeabi-v7a` is for 32-bit ARM-based CPUs
- `arm64-v8a` is for 64-bit ARMv8-A based CPUs
- `x86_64` and `x86` are for emulators
