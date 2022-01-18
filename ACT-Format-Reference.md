*All information here is to my best knowledge, is is not proven by any official reference manual by Microsoft or [[Terminal Reality]].*

ACT files are files containing an indexed list of colors. The are used to color [[RAW files|RAW format reference]], which only contain color indexes instead of real colors. ACT stands for _Adobe Color Table_.

## Description

Each color contained has the length of 3 byte. Each byte represents one color component in the RGB color model. The position of the color in the file is its index (starting from 0).

The amount of colors `numColors` is the file size divided by 3.

Example: The MTM2 crazy98.pod contains the file `ART\BACKHOE.ACT`. The color at index 1 is `0x03 0x01 0x01` which in RGB is a slightly lighter black.

## Structure

The ACT file structure is as follows:

```c
color[0]
...
color[numColors - 1]
```

With decomposition:

```c
color[i] = component[i][0], component[i][1], component[i][2]
```

With variables:

```c
component[i][j]: color component in range [0...255]
```

### REWiki
These are VGA color palettes. They are exactly 768 bytes long. Every color is defined as RGB triple (3 * 8-bit). All in-game textures only use the first 240 palette entries. The last 16 are reserved for the sky texture. This way, every planet can have different cloud colors while maintaining the correct colors for all other textures. If the ACT file is specified as "sky palette" in the LVL file, the entries 193...208 define the background gradient - from the sky color to the fog/atmosphere color. If the sky color (entry 193) is black, the stars become visible. These 16 entries are mapped to the last 16 entries of the "global" palette in-game. When the cloud texture uses this 16 color indexes, it can be colored independend of the other textures.