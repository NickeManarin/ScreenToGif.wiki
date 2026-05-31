## Unable to download Gifski

When trying to download Gifski via the `Options > Extras`, I get an error message like this one:

> The underlying connection was closed: An unexpected error occurred on a send.

This usually happens because you can't access the download link due to some restrictions by your network provider.
(The file is stored inside GitHub, which may be blocked)

You can download manually Gifski via this link:
* [Original link (Github).](https://github.com/ImageOptim/gifski/releases/latest)

Then open the compacted file and extract the "gifski.dll" file. 
Store it somewhere (like `C:\Users\[user]\AppData\Roaming\ScreenToGif\Plugins`).
Then go to the app and open Options > Extras and select `gifski.dll`.
