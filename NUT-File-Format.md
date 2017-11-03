# General Information
* **Format Name:** NUT
* **Found in:** Gamecube/Wii and possibly other Nintendo related games
* **Type:** Multi-texture archive
* **Endianness:** Big Endian
* **Rainbow's implementation:** [NUTTexture.Serializer](https://github.com/marco-calautti/Rainbow/blob/master/Rainbow.ImgLib/ImgLib/Formats/Implementation/NUTTexture.Serializer.cs),
 [NamcoTexture.Serializer](https://github.com/marco-calautti/Rainbow/blob/master/Rainbow.ImgLib/ImgLib/Formats/Implementation/NamcoTexture.Serializer.cs)
* **Additional info:** Specialized version of a more general format supposedly developed by Namco
# Format Specification

## Main Header

<table>
 <thead>
  <tr><th>Offset</th><th>Description</th><th>Type</th><th>Length</th><th>Value</th></tr>
 </thead>
 <tbody>
  <tr><td>0x0</td><td>Magic identifier</td><td>String</td><td>4</td><td>"NUTC"</td></tr>
  <tr><td>0x4</td><td>Format version</td><td>uint16</td><td>2</td><td>Known values: 0x8002</td></tr>
  <tr><td>0x6</td><td> "ntextures" : Number of textures</td><td>uint16</td><td>2</td><td>-</td></tr>
  <tr><td>0x8</td><td>Padding</td><td>Padding</td><td>0x18</td><td>0</td></tr>
 </tbody>
</table>

After the main header, there are "ntextures" textures.
## Texture

Each texture has its own header, followed by image and (eventually) palette data.

### Texture Header

<table>
 <thead>
  <tr><th>Relative offset</th><th>Description</th><th>Type</th><th>Length</th><th>Value</th></tr>
 </thead>
 <tbody>
  <tr><td>0x0</td><td>Length of texture including header (in bytes)</td><td>uint32</td><td>4</td><td>-</td></tr>
  <tr><td>0x4</td><td>"pal_length": Length of palette data (in bytes)</td><td>uint32</td><td>4</td><td>-</td></tr>
  <tr><td>0x8</td><td>"img_length": Length of image data (in bytes)</td><td>uint32</td><td>4</td><td>-</td></tr>
  <tr><td>0xC</td><td>"header_length": length of this texture header (in bytes)</td><td>uint16</td><td>2</td><td>-</td></tr>
  <tr><td>0xE</td><td>"ncolors": Number of colors in each palette</td><td>uint16</td><td>2</td>
<td>

<table>
<thead>
<tr><th>Value</th><th>Description</th></tr>
</thead>
<tbody>
<tr><td>0</td><td>This texture has no palette (it is a direct color image).</td></tr>
<tr><td> &lt;=0x10 (16)</td><td>This texture's image data is encoded as 4 bits indexes (see Image data format field below).</td></tr>
<tr><td>&lt;=0x100 (256)</td><td>This texture's image data is encoded as 8 bits indexes (see Image data format field below).</td></tr>
</tbody>
</table>

</td>
</tr>

  <tr><td>0x10</td><td>Texture format</td><td>uint8</td><td>1</td><td>0</td></tr>
  <tr><td>0x11</td><td>"nmipmaps": Number of Mipmaps</td><td>uint8</td><td>1</td>
<td>

<table>
<thead>
<tr><th>Value</th><th>Description</th></tr>
</thead>
<tbody>
<tr><td>1</td><td>Image data contains only the texture (This value is valid for both direct color and paletted textures).</td></tr>
<tr><td>&gt;1</td><td>Image data contains the texture and after that "nmipmaps"-1 copies of it, each with width/2 and height/2, width/4 and height/4, etc. (Values &gt;1 are only valid if the texture is not paletted.</td></tr>
</tbody>
</table>

</td>
</tr>
  <tr><td>0x12</td><td>Palette format</td><td>uint8</td><td>1</td>
<td>

<table>
<thead>
<tr><th>Value</th><th>Description</th></tr>
</thead>
<tbody>
<tr><td>0</td><td>Texture has no palette (it is a direct color image)</td></tr>
<tr><td>1</td><td>Palette is a sequence of colors encoded as <a href="https://github.com/marco-calautti/Rainbow/wiki/RGB565">RGB565</a></td></tr>
<tr><td>2</td><td>Palette is a sequence of colors encoded as <a href="https://github.com/marco-calautti/Rainbow/wiki/RGB5A3">RGB5A3</a></td></tr>
<tr><td>3</td><td>Palette is a sequence of colors encoded as <a href="https://github.com/marco-calautti/Rainbow/wiki/IA8">IA8</a></td></tr>
<tr><td>0xB</td><td>Palette is a sequence of colors encoded as <a href="https://github.com/marco-calautti/Rainbow/wiki/IA8">IA8</a> (not 100% sure about this)</td></tr>
</tbody>
</table>

</td>
</tr>
<tr><td>0x13</td><td>Image data format</td><td>uint8</td><td>1</td>
<td>

<table>
<thead>
<tr><th>Value</th><th>Description</th></tr>
</thead>
<tbody>
<tr><td>3</td><td>Valid only for direct color textures. Image data is <a href="#">Planar, 2 planes</a>, encoded as <a href="#">ARGB8</a></td></tr>
<tr><td>4</td><td>Valid only for direct color textures. Image data is encoded as <a href="#">GamecubeDXT1</a></td></tr>
<tr><td>5</td><td>Valid only for paletted textures. Image data is encoded as 4 bits per pixel (bpp) indexes <a href="#">Indexed4Bpp</a></td></tr>
<tr><td>6</td><td>Valid only for paletted textures. Image data is encoded as 8 bits per pixel (bpp) indexes <a href="#">Indexed8Bpp</a></td></tr>
<tr><td>0xA</td><td>Valid only for direct color textures. Image data is encoded as <a href="https://github.com/marco-calautti/Rainbow/wiki/I8">I8</a></td></tr>
<tr><td>0xB</td><td>Valid only for direct color textures. Image data is encoded as <a href="https://github.com/marco-calautti/Rainbow/wiki/IA8">IA8</a></td></tr>
</tbody>
</table>

</td>
</tr>
  <tr><td>0x14</td><td>Width</td><td>uint16</td><td>2</td><td>Width in pixel of this texture.</td></tr>
  <tr><td>0x16</td><td>Height</td><td>uint16</td><td>2</td><td>Height in pixel of this texture.</td></tr>
  <tr><td>0x18</td><td>Hardware related data</td><td>bytes</td><td>24</td><td>Data only useful for the underlying hardware.</td></tr>
  <tr><td>0x30</td><td>Custom User data (optional)</td><td>bytes</td><td>"header_length"-<br/>0x30</td><td>Additional, optional data added by the game's developers.</td></tr>
 </tbody>
</table>

### Image data
<table>
<thead><tr><th>Description</th></tr></thead>
<tbody>
<tr><td>Texture data</td></tr>
<tr><td>Texture's Mipmap data 1</td></tr>
<tr><td>Texture's Mipmap data 2</td></tr>
<tr><td>...</td></tr>
<tr><td>Texture's Mipmap data "nmipmaps"-1</td></tr>
</tbody>
</table>

### Palette data (only for textures with palettes)

Using the length of the palette data "palette_length", the number of colors "ncolors" and the palette format field, one can derive the number of palettes inside the Palette data.

The calculation is as follows:
First, compute the size of a single color in the palette data "color_size", according to the palette format.
Then, the number of palettes is given by "npalettes" = "palette_length" / ("ncolors" x "color_size").

<table>
<thead><tr><th>Description</th></tr></thead>
<tbody>
<tr><td>Palette 1</td></tr>
<tr><td>Palette 2</td></tr>
<tr><td>...</td></tr>
<tr><td>Palette "npalettes"</td></tr>
</tbody>
</table>

### Trailing padding

Since each Texture header contains uint32 fields, it is probably needed to pad the end of each texture in order to 4-byte align the address of the next Texture header, as some CPUs (not sure about GC/Wii's) might not support unaligned reads.