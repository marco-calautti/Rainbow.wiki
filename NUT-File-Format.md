## General Information
* **Format Name:** NUT
* **Found in:** Gamecube/Wii and possibly other Nintendo related games
* **Type:** Multi-texture archive
* **Endiannes:** Big Endian

## Format Specification

### Main Header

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

After the main header, there are "ntextures" textures. Each texture has its own header.
### Texture

Each texture has its own header, followed by image and (eventually) palette data.

<table>
 <thead>
  <tr><th>Relative offset</th><th>Description</th><th>Type</th><th>Length</th><th>Value</th></tr>
 </thead>
 <tbody>
  <tr><td>0x0</td><td>Length of texture including header (in bytes)</td><td>uint32</td><td>4</td><td>-</td></tr>
  <tr><td>0x4</td><td>"pal_length": Length of palette data (in bytes)</td><td>uint32</td><td>4</td><td>-</td></tr>
  <tr><td>0x8</td><td>"img:length": Length of image data (in bytes)</td><td>uint32</td><td>4</td><td>-</td></tr>
  <tr><td>0xC</td><td>"header_length": length of this texture header (in bytes)</td><td>uint16</td><td>2</td><td>-</td></tr>
  <tr><td>0xE</td><td>Palette's colors count</td><td>uint16</td><td>2</td><td>Non-zero if "pal_length" != 0</td></tr>
  <tr><td>-</td><td>To be continued...</td><td>-</td><td>-</td><td>-</td></tr>

 </tbody>