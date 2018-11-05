## Exporting as Gifs

<p align="center"><img alt="output types" src="https://github.com/NickeManarin/ScreenToGif-Website/blob/master/wiki/Gif-Encoders.png"/></p>

You can export your project as **Gif** using 5 different types of encoders:

### Encoder: _2.0_ 
<p align="center"><img alt="output v2" src="https://github.com/NickeManarin/ScreenToGif-Website/blob/master/wiki/Gif-Encoder-v2.png"/></p>

It's the newest encoder available. It uses the Octree algorithm to reduce the number of colors to 256. It produces a noticeable [color banding](https://en.wikipedia.org/wiki/Colour_banding), so it's best suited for animations with less colors and no gradients. For example, a recording of simple page (such as GitHub) will output an acceptable gif.

> <p align="center"><img alt="example gif v2" src="https://github.com/NickeManarin/ScreenToGif-Website/blob/master/wiki/Example-v2-Less.gif"/></p>Size: 74.7KB

You can notice that this gif has some subtle artifacts (see the tags, when I'm hovering with the cursor). What happens is that the first frame colors are out of sync with the color of the frame after the cursor leaves hovering the tag.

It's caused because the first frame needs to be fully encoded (all pixels are there to be quantized, color-reduced), but the frame where the cursor moves only has those pixels to be encoded (the ones that changed).
Less pixels to be encoded, means more color integrity.

### Encoder: _1.0_
 <p align="center"><img alt="output v1" src="https://github.com/NickeManarin/ScreenToGif-Website/blob/master/wiki/Gif-Encoder-v1.png"/></p>

This is the older encoder created for this app. It's similar to _Encoder 2.0_, but it usually creates a gif with better colors and a little bit bigger in file size.

> <p align="center"><img alt="example gif v1" src="https://github.com/NickeManarin/ScreenToGif-Website/blob/master/wiki/Example-v1-Less.gif"/></p> Size: 111 KB

### Encoder: _System_
 <p align="center"><img alt="output system" src="https://github.com/NickeManarin/ScreenToGif-Website/blob/master/wiki/Gif-Encoder-System.png"/></p>

This encoder uses a default palette, so the gif quality will be noisy, with lots of dither.
You can control the looping of the gif.

> <p align="center"><img alt="example gif system" src="https://github.com/NickeManarin/ScreenToGif-Website/blob/master/wiki/Example-System-Less.gif"/></p>Size: 1.75 MB

### Encoder: _FFmpeg_ 
 <p align="center"><img alt="output ffmpeg" src="https://github.com/NickeManarin/ScreenToGif-Website/blob/master/wiki/Gif-Encoder-FFmpeg.png"/></p>

With this encoder, the configuration is set via text. The commands are passed to FFmpeg during the encoding. This is the default configuration (if you lost it):

> -lavfi palettegen=stats_mode=diff[pal],[0:v][pal]paletteuse=new=1:diff_mode=rectangle

If you wish to tweak that command, take a look at the [FFmpeg documentation](https://ffmpeg.org/ffmpeg.html).

> <p align="center"><img alt="example gif ffmpeg" src="https://github.com/NickeManarin/ScreenToGif-Website/blob/master/wiki/Example-FFmpeg-Less.gif"/></p> Size: 41.7 KB

In order to export using this encoder, [you'll need to download FFmpeg](https://github.com/NickeManarin/ScreenToGif/wiki/Help-%E2%96%AA-Options-%E2%9A%99%EF%B8%8F).

### Encoder: _Gifski_ 
 <p align="center"><img alt="output gifski" src="https://github.com/NickeManarin/ScreenToGif-Website/blob/master/wiki/Gif-Encoder-Gifski.png"/></p>

Use the slider to change the quality of the output gif. The greater the value (slider more to the left), the better the final gif is.

> <p align="center"><img alt="example gif gifski" src="https://github.com/NickeManarin/ScreenToGif-Website/blob/master/wiki/Example-Gifski-Less.gif"/></p> Size: 375 KB

In order to export using this encoder, [you'll need to download Gifski](https://github.com/NickeManarin/ScreenToGif/wiki/Help-%E2%96%AA-Options-%E2%9A%99%EF%B8%8F).