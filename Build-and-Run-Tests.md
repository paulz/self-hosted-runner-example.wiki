# Continuous Integration

This is the main workflow to build and test the app on iOS Simulator.

https://gist.github.com/paulz/467d8eca5b08a59798c7cf7b76185d71

The above example has 3 shell scripts:
- `resolve-swift-package-dependencies.zsh` to resolve Xcode Swift Package dependencies with retry
- `xcbuild-retry-clean.zsh` to build incrementally and if it fails use clean build
- `slather-coverage.zsh` to extract coverage from test run

### Resolve Swift Packages Dependencies with one clean retry
### Try incremental build and if fails retry clean
### Test coverage reports