# General Information
* **Codec Name:** RGB5A3
* **Found in:** Gamecube/Wii games and possibly other Nintendo related games
* **Type:** Color encoding
* **Endianness:** Any
* **Rainbow's implementation:** [ColorCodecRGB5A3](https://github.com/marco-calautti/Rainbow/blob/master/Rainbow.ImgLib/ImgLib/Encoding/Implementation/ColorCodecRGB5A3.cs), [ImageUtils](https://github.com/marco-calautti/Rainbow/blob/master/Rainbow.ImgLib/ImgLib/Common/ImageUtils.cs).Conv3To8/Conv4To8/Conv5To8/Conv8To3/Conv8To4/Conv8To5
* **Additional info:** N/A

# Codec Specification

Each RGB5A3 color is encoded as a uint16 (two bytes). If the most significant bit is set to 1, then the color is fully opaque (alpha=255) and the encoding is as follows:

`uint16 color = 1RRRRRGGGGGBBBBB`

If the most significant bit is 0, then the alpha channel is encoded as well:

`uint16 color = 0AAARRRRGGGGBBBB`

One may be tempted, for example in the second case, to decode the channels above to a full 8-bit RGBA color as follows:

```
uint8 alpha = AAA << 5
uint8 red = RRRR << 4

uint8 green = GGGG << 4

uint8 blue = BBBB << 4
```
However this is not correct, as for example decoding the maximum value for the red channel RRRR=1111 will not give
the maximum value for the red channel in full 8-bits. Indeed:

`uint8 red = 1111<<4 = 11110000 = 240`

and not 255.

The decoder and the encoder have to uniformly map each 3/4/5 bit value to the corresponding 8-bit one and viceversa.

Please refer to [ImageUtils](https://github.com/marco-calautti/Rainbow/blob/master/Rainbow.ImgLib/ImgLib/Common/ImageUtils.cs)'s methods specified in the General Information section.