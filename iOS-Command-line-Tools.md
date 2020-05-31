## Working with iOS Simulators

### Pre-reqs

Install Xcode, then run `xcode-select --install` for the prompt to install command-line tools.

Use `simctl` to manage iOS simulators. Run `xcrun simctl --help` for full usage.

### List available simulators

List available device types (i.e. device models)

    xcrun simctl list devicetypes

List available runtimes (i.e. OS versions)

    xcrun simctl list runtimes

List available simulators (device type + runtime pairs)

    xcrun simctl list devices

### Start a simulator

Use a device id from `xcrun simctl list devices` e.g.

    -- iOS 13.5 --
        iPhone 8 (5E71F5DA-CC6D-4B75-8BF3-CD29650BAF49) (Shutdown) 
        iPhone 8 Plus (23F1B081-6EA4-49A4-88FC-A954F54BD846) (Shutdown) 
        ...

Boot a device with `xcrun simctl boot 5E71F5DA-CC6D-4B75-8BF3-CD29650BAF49`

### Install an app

Install a `.app` on a given device id

        xcrun simctl install 5E71F5DA-CC6D-4B75-8BF3-CD29650BAF49 /path/to/example.app

### Create a simulator

1. Get the device type id from `xcrun simctl list devicetypes`

        == Device Types ==
        iPhone 4s (com.apple.CoreSimulator.SimDeviceType.iPhone-4s)
        iPhone 5 (com.apple.CoreSimulator.SimDeviceType.iPhone-5)
        ...

2. Get the runtime from `xcrun simctl list runtimes`

        == Runtimes ==
        iOS 10.3 (10.3.1 - 14E8301) - com.apple.CoreSimulator.SimRuntime.iOS-10-3 
        iOS 11.4 (11.4 - 15F79) - com.apple.CoreSimulator.SimRuntime.iOS-11-4 
        ...

3. Create a simulator

        xcrun simctl create my-simulator com.apple.CoreSimulator.SimDeviceType.iPhone-5 com.apple.CoreSimulator.SimRuntime.iOS-10-3
   
This will return a uuid (e.g. `C3AFBED3-9D36-486B-9A49-1DC3B0EC3F1A`) you can use to boot the simulator.

### Clear, shutdown and delete simulators

Clean simulator state

        xcrun simctl erase C3AFBED3-9D36-486B-9A49-1DC3B0EC3F1A

Shutdown a simulator

        xcrun simctl shutdown C3AFBED3-9D36-486B-9A49-1DC3B0EC3F1A 2> /dev/null

Delete a simulator

        xcrun simctl shutdown C3AFBED3-9D36-486B-9A49-1DC3B0EC3F1A 2> /dev/null

## Working with iOS Devices

### Pre-reqs

Install [Apple Configurator 2](https://itunes.apple.com/hu/app/apple-configurator-2/id1037126344)

Open and go to `Apple Configurator 2` > `Install Automation Tools` to install `cfgutil`

### Install an app

Connect a device via USB then do `cfgutil install-app [PATH_TO_IPA]` to install an app.

If there are multiple devices connected, run `cfgutil list` to get the `ECID` to specify which device to install to.