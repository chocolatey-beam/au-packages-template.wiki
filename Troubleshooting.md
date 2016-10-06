# Troubleshooting

## Invoke-WebRequest can block the updater

This function is buggy (see https://github.com/majkinetor/chocolatey/issues/12) and if updater blocks it's usually enough to add or remove `UseBasicParsing` parameter. This always manifest when calling `updateall` and not individual `update.ps1` package updaters. 

## Invoke-WebRequest - Internet Explorer engine is not available

When you use `iwr` without `UseBasicParsing` option if you never run Internet Explorer before this is what you might encoutner:

```
The response content cannot be parsed because the Internet Explorer engine is not available, or Internet Explorer's first-launch configuration is not complete. Specify the UseBasicParsing parameter and try again.
```

To fix it, import this registry file:

```
Windows Registry Editor Version 5.00

;Disable IE11 Welcome Screen
[HKEY_LOCAL_MACHINE\Software\Policies\Microsoft\Internet Explorer\Main]
"DisableFirstRunCustomize"=dword:00000001
```