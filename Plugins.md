# Plugins

## [Gist](https://github.com/majkinetor/au/blob/master/AU/Plugins/Gist.ps1)

In order to create gist under your user name you need to give the plugin your gist id.

* Log into https://gist.github.com with the user you want to use to perform commits and pushes to git.
* Create an empty gist (secret or not). Grab the id at the end of it - `https://gist.github.com/name/{id}`. Set it as `gist_id` environment variable - `appveyor.yml` and/or `update_vars.ps1`.
* Create [Github personal access token](https://help.github.com/articles/creating-an-access-token-for-command-line-use/) and make sure token has _gist_ scope selected. Authenticating with username and password isn't supported for security reasons.