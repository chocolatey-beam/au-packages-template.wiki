# GitHub Actions Setup

You can make Chocolatey-AU updater run on GitHub Actions as an alternative to AppVeyor.

For this to work you must create the `.github/workflows/` directory in your package repository root. The template provides two workflows - `update.yml` for automatic package updates and `validate.yml` for code quality checks.

**Contents:**
- [Setup](#setup)
- [Workflows](#workflows)
- [Sending commands](#sending-commands-via-commit-message)
- [Troubleshooting](#troubleshooting)
- [Notes](#notes)

## Setup

The update workflow is disabled by default in the template. To enable it you need to configure secrets and uncomment the workflow trigger.

First, create a gist that will hold update reports. Go to https://gist.github.com and create a new gist with any name and placeholder content. Copy the gist ID from the URL (the part after your username).

Next, configure repository secrets. Go to your repository Settings → Secrets and variables → Actions and add two secrets:

* `API_KEY` - GitHub Personal Access Token with `gist` scope. Create one at https://github.com/settings/tokens and select the gist permission.
* `CHOCOLATEY_API_KEY` - Your Chocolatey API key from https://community.chocolatey.org/account

Now edit `.github/workflows/update.yml` and uncomment the `on:` section at the top of the file. Update the `gist_id` value with your gist ID. You can also adjust the schedule if you want updates more or less frequently than the default weekly run.

This is enough to make GitHub Actions run the build. The workflow will install Chocolatey-AU, run `Update-Packages.ps1`, push updated packages, and update your gist with results.

The validation workflow runs automatically on push and pull requests. It checks code quality using PSScriptAnalyzer and requires no configuration.

## Workflows

### update.yml

This workflow checks for package updates, builds updated packages, and pushes them to Chocolatey. It uses the same environment variables as AppVeyor for compatibility. The workflow runs `Update-Packages.ps1` which calls the AU `Update-AUPackages` function with configured options.

You can trigger this workflow manually from the Actions tab in your repository, or let it run on schedule. The schedule uses cron syntax - use [crontab.guru](https://crontab.guru/) for help with custom schedules.

### validate.yml

This workflow runs PSScriptAnalyzer on all PowerShell files to ensure code quality and consistent formatting. It runs automatically on push and pull requests to the master branch. If any issues are found, the workflow fails and shows the problems in the build log.

## Sending Commands via Commit Message

You can force package updates via commit messages similar to AppVeyor:

    git commit -m '[AU pkg1 pkg2:ver2]' --allow-empty
    git push

However, the default template workflow only runs on schedule or manual trigger, not on push. If you want commit message commands to work, add `push` to the workflow triggers.

## Troubleshooting

If the workflow doesn't run, verify the `on:` section is uncommented and the workflow is enabled in the Actions tab. If push fails with authentication errors, check that your `CHOCOLATEY_API_KEY` secret is set correctly and the key is valid. If gist updates fail, verify your `API_KEY` token has the `gist` scope.

For package update failures, check the workflow logs for specific errors. You can test packages locally with `$au_Force = $true; .\update.ps1` in the package directory.

## Notes

* GitHub Actions uses PowerShell 7 by default. The template includes a compatibility workaround for PowerShell 7.3.0+ breaking changes. See [POWERSHELL7.md](https://github.com/chocolatey-beam/au-packages-template/blob/master/POWERSHELL7.md) for details.
* GitHub Actions runs on `windows-latest` (currently Windows Server 2022).
* Secrets are encrypted and not visible in logs.
* Free tier includes 2,000 minutes/month for private repositories (unlimited for public).
* Workflow runs are retained for 90 days.

