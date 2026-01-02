Welcome to Chocolatey-AU wiki.

To start using Chocolatey-AU quickly you can use one of the following:

* Fork https://github.com/chocolatey-beam/au-packages-template
This repository contains everything you need to quickly get started running your updater locally and/or with AppVeyor or GitHub Actions.
* Fork https://github.com/chocolatey/chocolatey-packages-template
This repository may be used by people who already have existing automatic packages using [Ketarin](https://chocolatey.org/packages/ketarin)/[ChocolateyPackageUpdater](https://chocolatey.org/packages/chocolateypackageupdater) combo and want to keep them or migrate them to Chocolatey-AU. It contains tools that are not required when using Chocolatey-AU.

After you forked one of the two repositories, rename it to something like `chocolatey-packages` (on GitHub - go into Settings, Repository name and rename), clone it locally and follow the instructions in their README.

See sidebar for topics and feel free to contribute ( any user can edit the wiki ).

## Environment variables

In [default template](https://github.com/chocolatey-beam/au-packages-template) Chocolatey-AU uses few environment variables to configure Chocolatey-AU update options. Those variables are set in two places, depending on where you run the updater. You can currently run the updater either on your own machine (local run) or using AppVeyor/GitHub Actions.

### Local run

To run updater on your own machine, copy the file [update_vars_default.ps1](https://github.com/chocolatey-beam/au-packages-template/blob/master/update_vars_default.ps1) and rename it to `update_vars.ps1`. After you set the variables here, next `Update-Packages.ps1` run will take them into account. You are responsible for securing the access to this file (do not include it in the repository).

### AppVeyor

To run updater on [[AppVeyor]], edit the [.appveyor.yml environment section](https://github.com/chocolatey-beam/au-packages-template/blob/master/.appveyor.yml#L13-L40). Use secure variables to protect sensitive data.

### GitHub Actions

To run updater with GitHub Actions, configure repository secrets as described in the [README](https://github.com/chocolatey-beam/au-packages-template#github-actions-setup). The workflow uses the same environment variables as AppVeyor.
