https://gist.github.com/paulz/391c09b3479e669f5b619cd4acb24cce

Weekly PR to update dependencies:
  - Swift Packages
  - Github actions

Note:
1. Concurrency group with automatic cancellations of previous runs to allow single PR at a time
1. Clone swift packages into fresh temporary directory to trick Xcode to update
1. Update local swift package dependencies
1. Report Pull Request Number and URL in runner logs