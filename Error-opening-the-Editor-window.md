### Overview

For some users with `Windows 7 (SP1)` machines, the app crashes while opening the **Editor** window (_right after the recording, for example_), with messages like these:

> Provide value on 'System.Windows.Markup.StaticExtension' threw an exception.

<p align="center"><img alt="output types" src="https://github.com/NickeManarin/ScreenToGif-Website/blob/master/wiki/Issues-Editor-Load.png"/></p>

<p align="center"><img alt="output types" src="https://github.com/NickeManarin/ScreenToGif-Website/blob/master/wiki/Issues-Editor-Load2.png"/></p>

### Cause

Keeping it short, _**this issue is caused by a faulty .Net Framework 4.7.1 update**_.

And if looked deeper, this shows up:

> No FontFamily element found in FontFamilyCollection that matches current OS or greater: Windows7SP1


### Solution
