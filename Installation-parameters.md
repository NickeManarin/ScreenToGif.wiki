## Switches
The MSI (installer) of this app has two switches that you can control while installing it via the command line:

`INSTALLDESKTOPSHORTCUT` adds or not the **desktop** shortcuts (yes/no).  
`INSTALLSHORTCUT` adds or not the **start menu** shortcuts (yes/no).  

> Starting with the installer of v2.20, [both of these properties are marked as secure](https://docs.microsoft.com/en-us/windows/win32/msi/securecustomproperties?redirectedfrom=MSDN), so they can be used with Intune, for example.

## Example
`msiexec /i ScreenToGif.2.20.Setup.msi /passive /norestart INSTALLDESKTOPSHORTCUT=yes INSTALLSHORTCUT=yes`

