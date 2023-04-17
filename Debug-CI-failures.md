Sometime we have unexpected CI failures

## Example:
> 2023-04-10T06:52:37.2358680Z Testing failed:
> 2023-04-10T06:52:37.2361990Z 	MyAppUITests-Runner (13051) encountered an error (Early unexpected exit, operation never finished bootstrapping - no restart will be attempted. (Underlying Error: Test crashed with signal kill before starting test execution. If you believe this error represents a bug, please attach the result bundle at /Users/runner/Library/Developer/Xcode/DerivedData/MyApp-aobsyihjasnswkhejlzatbezquej/Logs/Test/Test-MyApp-2023.04.10_06-39-04-+0000.xcresult))
> 2023-04-10T06:52:42.1693900Z 
> 2023-04-10T06:52:42.2115060Z ** TEST EXECUTE FAILED **

https://github.com/paulz/self-hosted-runner-example/actions/runs/4655206254/jobs/8237627316

here is the archive of the logs, since GitHub runs expire over time:
[example-ci-failure-logs_archive.zip](https://github.com/paulz/self-hosted-runner-example/wiki/files/example-ci-failure-logs_archive.zip)

Since the run was executed by runner in the cloud we could not access test result bundle.

For self-hosted runner, we could connect to the runner over screen share and inspect the result files.

Of course it's a good practice to attach logs and output to build artifacts. But sometimes it's hard to predict which files we would need to attach.