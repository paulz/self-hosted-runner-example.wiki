https://github.com/paulz/self-hosted-runner-example/blob/main/.github/workflows/update-dependencies.yml

Weekly PR to update dependencies:
  - Swift Packages
  - Ruby gems
  - NPM packages
  - Python packages
  - Github actions

Note:
1. Concurrency group with automatic cancellations of previous runs to allow single PR at a time
1. Clone swift packages into fresh temporary directory to trick Xcode to update
1. Update local swift package dependencies
1. Report Pull Request Number and URL in runner logs