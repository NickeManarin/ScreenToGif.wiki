## Switches
The MSI (installer) of this app has two switches that you can control while installing it via the command line:

`INSTALLDESKTOPSHORTCUT` adds or not the **desktop** shortcuts (yes/no).  
`INSTALLSHORTCUT` adds or not the **start menu** shortcuts (yes/no).  

## Example
`msiexec /i ScreenToGif.2.14.1.Setup.msi /passive /norestart INSTALLDESKTOPSHORTCUT=yes INSTALLSHORTCUT=yes`

