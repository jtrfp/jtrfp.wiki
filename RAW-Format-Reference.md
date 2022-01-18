*All information here is to my best knowledge, is is not proven by any official reference manual by Microsoft or [[Terminal Reality]].*

RAW files simply contain a (square) matrix of values or indexes.

## Description

### Textures

Textures in MTM are square with width and height equals `sideLength`. So the RAW file size is `sideLength^2`. As a texture each pixel is assigned a color from an [[ACT file|Act Format Reference]], where `value[i][j]` is an index in the color table.

### Height maps

RAW files are also used for the height maps of the individual tracks.

_More information to come._

### Other

There are also non square RAW files. Don't know why at the moment.

_More information to come._

## Structure

The RAW file structure is as follows (for square RAW files):

```c
value[0][0]
value[0][1]
...
value[sideLength - 1][sideLength - 2]
value[sideLength - 1][sideLength - 1]
```

With variables:

```c
value[i][j]: index or numeric value in range [0...255]
```

### REWiki
This format is used for all textures in the game. No other graphic formats are used. The RAWs have no header so every texture file is assumed to be square and (of course) a power of 2. The only exceptions are the menu background graphics and the cockpit bitmap. They are 320x200. All RAWs are 8-bit. The maximum size for textures is 256^2. When using higher values, the textures simply shows the (changing) content of other RAM areas. RAWs are also used as heightmaps for terrain. The color index 0 (black) is often defined as transparent. This is used for tunnel entrances/exits and some effect animations. 