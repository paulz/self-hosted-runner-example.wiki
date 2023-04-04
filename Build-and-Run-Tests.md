# Continuous Integration

This is the main workflow to build and test the app on iOS Simulator.

https://gist.github.com/paulz/467d8eca5b08a59798c7cf7b76185d71

The above example has 3 shell scripts:
- `resolve-swift-package-dependencies.zsh` to resolve Xcode Swift Package dependencies with retry
- `xcbuild-retry-clean.zsh` to build incrementally and if it fails use clean build
- `slather-coverage.zsh` to extract coverage from test run

Here is details why we need these scripts and how they work

### Resolve Swift Packages Dependencies with one clean retry

`resolve-swift-package-dependencies.zsh` fixes the annoying problem with Xcode when it sometimes fails to resolve package dependencies. Script first tries resolve dependencies from the previous build. If it fails, then it cleans clone folder and retries.

### Try incremental build and if fails retry clean

`xcbuild-retry-clean.zsh` speeds up workflow by using Xcode incremental build. And if incremental build fails it retries clean build. It takes all arguments and pass them unchanged to xcodebuild

### Test coverage reports

`slather-coverage.zsh` uses [slather gem](https://github.com/SlatherOrg/slather) on CI to
1. upload coverage report to [coveralls](https://coveralls.io)
2. generate HTML coverage reports in html folder for artifacts
3. generate XML cobertura report in html folder for [5monkeys/cobertura-action](https://github.com/5monkeys/cobertura-action)
