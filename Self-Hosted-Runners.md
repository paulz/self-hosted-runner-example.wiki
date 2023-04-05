1. Fast
2. Free
2. Debuggable
3. Hardware connected

[[Mac Studio]]


## Setup Runners

1. In the `~/runners` directory, create a new `runner{i}` directory
1. Add arm runner. When running `./config.sh`, use all defaults except name the runner `runner{i}`
1. `./svc.sh install`
1. Update environment:

if you want to enable `nvm` and `rvm` for each runner
  `.env`

  ```
  GEM_HOME=$HOME/.gem
  ```

  `.runsvc.sh`

  ```
  # insert anything to setup env when running as a service
  source "$HOME/.rvm/scripts/rvm"
  export NVM_DIR="$HOME/.nvm"
  [ -s "$NVM_DIR/nvm.sh" ] && \. "$NVM_DIR/nvm.sh"  # This loads nvm
  ```

5. `./svc.sh start`

### Create simulators for runners

They should be named: `ipad-runner1` for runner1 and so on, until runner{i}. We can use same iPad model for all runners.

    ./scripts/create-simulators.zsh

Tailor script to your project needs, here is an example: https://gist.github.com/paulz/cdbf346461d360caa98d2b0d807b728c

For example:

```
xcrun simctl list devices -v | grep runner
    ipad-runner3 (2DB89916-83E5-45DA-AC03-ACA549FD0CA3) (Shutdown) 
    ipad-runner6 (78FAD911-58E1-42F2-B74E-486333786442) (Shutdown) 
    ipad-runner4 (677082FF-6F14-4E62-8C05-B58B419E3863) (Shutdown) 
    ipad-runner5 (2AE6DFA9-A87E-431D-A34C-DFB65E539D99) (Shutdown) 
    ipad-runner2 (5590AF3B-CACC-4191-AF8A-38658AC34911) (Booted) 
    ipad-runner1 (83DAE17A-3285-4757-BB29-4C99DDA8D808) (Booted) 
```
