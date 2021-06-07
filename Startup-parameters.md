## Arguments
The app can interpret these parameters when starting:

| Argument | Parameters | Name | Observation | Example |
|:---------|:-----------|:-----|:------------|:--------|
| `-lang`<br>`/lang`| Language codes,<br>such as `pt`, `ru` or `es-AR` | Localization selection | Alters the localization of the whole app. | `ScreenToGif.exe -lang pt` |
| `-softmode`<br>`/softmode`<br>`-sm`<br>`/sm` | `<none>` | Software UI render mode | Forces the UI render to be<br>done via software mode. | `ScreenToGif.exe -sm` |
| `-hardmode`<br>`/hardmode`<br>`-hm`<br>`/hm` | `<none>` | Hardware UI render mode | Forces the UI render to be<br>done via hardware mode. | `ScreenToGif.exe -hm` |
| `-new`<br>`/new`<br>`-n`<br>`/n` | `<none>` | New instance | Forces a new instance to open.<br>`(>= v2.32)` | `ScreenToGif.exe -n` |
| `-open`<br>`/open`<br>`-o`<br>`/o` | `minimized`/`min`/`m`<br>`startup`/`start`/`up`<br>`screen-recorder`/`screen`/`s`<br>`webcam-recorder`/`webcam`/`w`<br>`board-recorder`/`board`/`b`<br>`editor`/`e`<br>`options`/`o` | Open window | Opens a window passed as parameter.<br>`(>= v2.32)` | `ScreenToGif.exe -open screen`<br>`ScreenToGif.exe -open options`<br>`ScreenToGif.exe -open e` |
| `-region`<br>`/region`<br>`-r`<br>`/r` | `Rect` structure:<br> `100,200,500,250` | Region | Sets the capture region for the screen recorder.<br>`(>= v2.32)` | `ScreenToGif.exe -r 50,40,100,200` |
| `-frequency`<br>`/frequency`<br>`-framerate`<br>`/framerate`<br>`-f`<br>`/f` | `15fps`<br>`20fpm`<br>`45fph`<br>`manual`<br>`interaction` | Capture frequency | Sets the capture frequency for the screen recorder.<br>`(>= v2.32)` | `ScreenToGif.exe -f 60fps` |
| `-limit`<br>`/limit`<br>`-l`<br>`/l` | `TimeSpan` structure:<br>`00:01:30` as 1m30s<br>`1:25` as 1h25m | Time limit | Sets a capture time limit for the screen recorder.<br>Limit is ignored if user pauses or closes the recorder.<br>Doesn't work with manual and interaction capture frequencies.<br>`(>= v2.32)` | `ScreenToGif.exe -l 00:01:10` |
| `-capture`<br>`/capture`<br>`-c`<br>`/c` | `<none>` | Start capture | Starts capture of the screen recorder.<br>You need to set the screen recorder to open for this command to work.<br>Doesn't work with manual and interaction capture frequencies.<br>`(>= v2.32)` | `ScreenToGif.exe -n -o s -r 300,300,400,250 -f 15fps -l 00:00:06 -c` |

## Example
`./ScreenToGif.exe -lang pt -sm`
