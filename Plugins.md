# Plugins

[AU plugins](https://github.com/majkinetor/au/blob/master/AU/Plugins) are configured using parameters passed in the [HashTable] contained in the Options under the key that is named by the plugin. The AU will then call `PluginName.ps1` and pass it `$Options.PluginName`.

Default [update_all.ps1](https://github.com/majkinetor/au/blob/master/update_all_default.ps1) uses environment variables to configure some options. If you use [[AppVeyor]] set those variables in the `appveyor.yml` and to run it locally use [update_vars.ps1](https://github.com/majkinetor/au/blob/master/update_vars_default.ps1).

## [Gist](https://github.com/majkinetor/au/blob/master/AU/Plugins/Gist.ps1)

In order to create gist under your user name you need to give the plugin your gist id.

* Log into https://gist.github.com with the user you want to use.
* Create an empty gist (secret or not). Grab the id at the end of it - `https://gist.github.com/name/{id}`. Set it as `$Env:gist_id` environment variable.
* Create [Github personal access token](https://help.github.com/articles/creating-an-access-token-for-command-line-use/) and **make sure token has _gist_ scope selected**. Authenticating with username and password isn't supported for security reasons. Set it as `$Env:github_api_key` environment variable.

[Find all gists Update-AUPackages.md gists](https://gist.github.com/search?utf8=%E2%9C%93&q=Update-AUPackages.md&ref=searchresults)