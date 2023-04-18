Allows developer to connect remotely to CI to debug failures or configure machine.

See this project screen share workflow:

https://github.com/paulz/self-hosted-runner-example/blob/main/.github/workflows/screen-share.yml

This workflow can be used as is without any changes.

### Setup
1. Install ngrok

`brew install ngrok`

2. Configure ngrok on the self hosted runner

See https://dashboard.ngrok.com/get-started/setup

### How to use it

1. run workflow
2. screen share job will open ngrok tunnel on a random port, like `2.tcp.ngrok.io:15237`
3. find URL to connect in the job log, it will look like `vnc://ci@2.tcp.ngrok.io:15237`, where `ci` is a username logged in into CI runner.
4. Open Finder, press Cmd-K and paste above URL
5. Enter password for the CI machine

![screen-share-login](https://github.com/paulz/self-hosted-runner-example/wiki/images/screen-share-login.png)

