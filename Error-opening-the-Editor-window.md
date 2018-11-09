### Overview

For some users with `Windows 7 (SP1)` machines, the app crashes while opening the **Editor** window (_right after the recording, for example_), with messages like these:

> Provide value on 'System.Windows.Markup.StaticExtension' threw an exception.

<p align="center"><img alt="output types" src="https://github.com/NickeManarin/ScreenToGif-Website/blob/master/wiki/Issues-Editor-Load.png"/></p>

<p align="center"><img alt="output types" src="https://github.com/NickeManarin/ScreenToGif-Website/blob/master/wiki/Issues-Editor-Load2.png"/></p>

### Cause

Keeping it short, _**this issue is caused by a faulty .Net Framework 4.7.1 update**_.

And if looked deeper, this shows up:

> No FontFamily element found in FontFamilyCollection that matches current OS or greater: Windows7SP1

It means that the problem is related to a missing font resource.

### Solution

Microsoft released a fix for this bug, you can take a look here:

https://github.com/dotnet/announcements/issues/53

Basically, you'll have to uninstall the faulty update or [you'll have to run a tool to fix the issue for you.](https://dotnetbinaries.blob.core.windows.net/kbassets/KB4074906/fixittool-KB4074906.exe).
