1. Fast
2. Cheap

## Setup
### [Auto login](https://support.apple.com/en-us/HT201476)

* username: `ci`
* password: see password manager or ask


### Lock Screen
- start screensaver - Never
- require password - Never

![lock-screen-settings](https://user-images.githubusercontent.com/59230/223791018-563ab122-c064-4c17-beff-e6d93b96317b.png)


### Screen Share

Enable remote management

### Power Management

- wake up on network
- prevent sleep
- wake up at 5 am
- startup after power failure

### Enable Xcode Automation

See https://keith.github.io/xcode-man-pages/automationmodetool.1.html

    automationmodetool enable-automationmode-without-authentication

### Disable Crash Report Dialogs

1. Install Xcode Additional Tools to `/Application/Xcode Additional Tools/`
2. Run `CrashReporterPrefs.app` and select Server as never show dialog but record crashes

### Schedule Daily Reboot

This is necessary to rest USB to connected iPad, otherwise it gets stuck with no iPad visible.

save this file to `/Library/LaunchDaemons/local.restart.plist` and reboot machine to allow launchd to schedule job:

```
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
    <dict>
        <key>Label</key>
        <string>local.restart</string>
        <key>Program</key>
        <string>/sbin/reboot</string>
        <key>StartCalendarInterval</key> 
        <dict>
            <key>Hour</key> 
            <integer>19</integer> 
            <key>Minute</key> 
            <integer>36</integer> 
        </dict>
    </dict>
</plist>
```

### Installed Software

1. Use shared developer account for AppStore: `developer@example.com`, login info in 1Password
   1. Xcode without automatic updates
   2. Disable automatic updates for OS and AppStore to allow developers to update when ready.

1. [uhubctl](https://github.com/mvp/uhubctl) - to power on/off USB devices via smart USB hub
```
    brew tap mvp/uhubctl https://github.com/mvp/uhubctl
    brew install uhubctl
```
2. [mobiledevice](https://github.com/imkira/mobiledevice) - to uninstall app on iPad
```
    brew install mobiledevice
```
3. [jq](https://github.com/stedolan/jq) - to parse JSON in command line (used to get screen share URL)
```
    brew install jq
```
3. [libimobiledevice](https://github.com/libimobiledevice/libimobiledevice) to restart connected iPad remotely with `idevicediagnostics restart`
```
    brew install libimobiledevice
```
4. [pbzip2](http://compression.ca/pbzip2/) to compress Xcode archives fast
```
    brew install pbzip2
```
5. nvm
6. rvm
7. [BluetoothCheckLauncher](https://github.com/paulz/BluetoothCheck/releases) to find devices on Bluetooth