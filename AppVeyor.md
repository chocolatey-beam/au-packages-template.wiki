You can make AU updater run on AppVeyor.

Here are some notes on AppVeyor usage:

- Once you have account, AppVeyor build is enabled by providing the `appveyor.yaml` file in the package repository root.
- To be able to use the same setup on both AppVeyor and local host make sure your [update_all.ps1](https://github.com/majkinetor/au/blob/master/update_all_default.ps1) script uses `update_vars.ps1`. This file defines the environment variables for the process. Those same variables should exist in `appveyor.yaml` section `environment`.
- Its advisable to disable build on push request as build will generally block due to the way AppVeyor handles secrets. Go to Repository Settings -> Webhooks and edit the appveyor hook and uncheck _Pull request_.