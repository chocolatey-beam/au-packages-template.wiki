# Troubleshooting

## Invoke-WebRequest can block the updater

This function is buggy (see https://github.com/majkinetor/chocolatey/issues/12) and if updater bloocks its usually enough to add or remove `UseBasicParsing` parameter. This always manifest when calling `updateall` and not individual `update.ps1` package updaters. 

The problem is reported [here](https://windowsserver.uservoice.com/forums/301869-powershell/suggestions/15692703-invoke-webrequest-returned-object-hangs-when-acces).