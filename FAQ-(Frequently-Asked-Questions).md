### Why can't I import videos?

![Without media features](https://github.com/NickeManarin/ScreenToGif-Website/blob/master/wiki/Without-Media-Features.png)

The tool that lets you import videos requires _Windows Media Player_ media features. So to enable the video importer, you need to turn '_WMP_' on.

Go to **Turn Windows features on or off**, scroll down until you see **Media Features**, check that option.

![Without media features](https://github.com/NickeManarin/ScreenToGif-Website/blob/master/wiki/Media-Features.png)

(I believe that some Windows version, such as **N**, are not distributed with _Windows Media Player_)

***

### How can I export the project to a video (MP4/WebM/AVI/WMV)?

Video export is handled by an external tool called **FFmpeg**.

In order to export the recording to a video file, you need to download that tool by accessing [this link from Zeranoe](https://ffmpeg.zeranoe.com/builds/).

![Zeranoe](https://github.com/NickeManarin/ScreenToGif-Website/blob/master/wiki/Zeranoe.png)

Finish downloading the zip file, open and copy the file called **ffmpeg.exe** and paste it somewhere else safe.

![Extract the file from the zip.](https://github.com/NickeManarin/ScreenToGif-Website/blob/master/wiki/Extract.png)

Open **ScreenToGif**, head over to **Options** > **Extras** and select the file that you just pasted.

![Extras, select FFmpeg.exe](https://github.com/NickeManarin/ScreenToGif-Website/blob/master/wiki/Extras.png)

After that, you just need to select output type **Video** and the encoder **FFmpeg**.

![FFmpeg](https://github.com/NickeManarin/ScreenToGif-Website/blob/master/wiki/SaveAs-Video.png)

***

### When starting the app, I receive a warning telling that I have to install Net Framework, why?

![Warning](https://github.com/NickeManarin/ScreenToGif-Website/blob/master/screenshots/NetWarning.png)

You have an older version of Net Framework. In order to run the app, download Net Framework 4.6.1 or newer directly from Microsoft.