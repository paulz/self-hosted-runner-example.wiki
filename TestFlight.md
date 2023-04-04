For continuous delivery many projects use TestFlight and fastlane to build upload app to the AppStore connect. Here is real life example of the workflow:

https://gist.github.com/paulz/d5570689dd98af0aee83dd5ed7f6d0b4

Note:
1. It is only triggered by developer requiring a string to say what to test.
1. It sets app build number to match GitHub Actions run number and it uses version offset if needed. This allows easily find which run made which version of the app. We use forever incrementing build number across app version numbers, that is to say 1.10(255) and 2.15(256) are versions produced by run 255 and 256 respectively.
1. It tags commit with version number
1. Unlocks keychain for code signing
1. Runs `fastlane release` command
1. Uploads build artifacts and also save Xcode archive on the CI machine in Xcode Organizer
1. Uploads dSYM - debug symbols to Crashlytics