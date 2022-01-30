*Terminal Velocity* was released in 1995. It was developed by [[Terminal Reality]] and published by 3D Realms. It is a science fiction flight simulator.

## Reference

Terminal Velocity uses the [[POD1 file format|Pod 1 Format Reference]] to store its data.

REWiki: '''Terminal Velocity''' stores its data files in .POD containers, which are a simple way of storing an entire directory structure, including paths. Only 2 .POD files are provided, STARTUP.POD and DISK.POD (floppy disk version) or CDROM.POD (CD version). An arbitrary number of PODs can be mounted by creating a file named POD.INI, which contains the number of PODs followed by the filenames. The game can be forced to use only external files by just writing a "0" in the POD.INI file. If a specified file does not exist, the game '''will''' crash. Most files are in plain text format (strings). So it's easy to change settings or even create completely new maps/missions. Every other file is mostly a table of 8-bit values (see below). The whole file system is 98% compatible to [[Fury³]], the successor of Terminal Velocity. That means you can run Terminal Velocity completely in the Fury³ environment and vice versa. But the Fury³ environment (although a win32 Application) is worse than Terminal Velocity's. 

All positions, angles, distances etc. are given in signed 32-bit integers. The terrain is a grid - 256x256 squares in size - defined by an 8-bit heightmap. One terrain square is exactly 1048576 (2^20) units wide - the whole map is 268435456 units wide but the coordinates are shifted in the range from  -134217728 to 134217727. Angles are counted clockwise. 65535 units = 360 degrees. Negative values are possible of course. Speeds are given in 1048576 units per second.  


It furthermore uses following file formats within the POD files:

 * [[ACT|Act Format Reference]]
 * ANI
 * [[BIN|Unofficial Bin File Format]]
 * DEF
 * DMO
 * FOG
 * LTE
 * LVL
 * MAP
 * MIC
 * MIX
 * MOD
 * NAV
 * NDX
 * PUP
 * QKE
 * [[RAW|Raw Format Reference]]
 * TDF
 * TEX
 * TNL
 * TXT
 * VOX
 * WAV

## Hardware Acceleration (REWiki)

Terminal Reality released a patch that allows the game to use hardware "acceleration" on a S3 ViRGE card. 

Advantages:

* textures are rendered with bilinear filtering
* the texture mapping is not distorted when vertices of a polygon lie outside the view (perspective correction)
* fog is also applied to objects
* sprites have soft, alpha blended edges
* the sky texture is not jerky 

Disadvantages:

* texture resolution is limited to ridiculous 32 x 32 pixels
* overall rendering speed is slow, most of the time around 20 fps
* transparent sprite rendering is VERY slow
* textures are not filtered across edges, leading to visible seams between polygons with identical texture
* helicopter's rotor texture is invisible
* the red screen when getting hit is rendered solid instead of transparent
* occasional flickering of polygons 
* when both the cloud texture and the stars are visible, the stars are messed up
* when raising the FOV, the whole scene gets messed up with misplaced and stretched polygons

Texture filtering and perspective correction can be disabled in the game's main menu but have no positive impact on the frame rate at all.
This patch also breaks compatibility with some levels from Fury³. The game crashes when trying to load the following levels:

* Sebek, level 2
* Tiamat, all levels
* Fury, level 2 and 3
* Futro, all levels
* Bion Battleship, all levels

The reason for this is not completely clear but in all cases except Sebek there is at least one model (.BIN) file that contains at least one unsupported polygon definition (block type 0x22). The problem with Sebek is unknown. The cobra boss (cobani.bin) is causing the crash but the reason is different. Interestingly, the wireframe "effect" of the underwater domes on Tiamat are rendered correctly. The only problem with them is they are not affected by fog.

## Tunnel crash in level 5-2 (LAVA.LVL)
_WDLMaster:_ Placing objects beyond a tunnel's segments can cause a crash.
The tunnel in 5-2 has a
length of 20 segments (20971520 units). The .DEF places 13 objects, of
which 4 lie beyond the max length of the tunnel. Object #9 is already 1020434
units beyond the maximum length and #12 even 8113560 units, which are 8 unallocated
tunnel segments. Depending on how fast you reach the exit, #9 can be seen
popping up in front of the exit portal as it crosses the plane between the
"void" and the last segment. This object alone does not yet crash the
game but some of the later ones do. The actual point and the circumstances at
which the crash EXACTLY occurs is unclear but it definitely crashes when
objects are a certain distance away from the max tunnel length.

Reducing the tunnel's segment count to low value (8) does not exacerbate the crash. It is possible that the engine allocates a minimum number of segments regardless of the specification by the .TNL file.

## More info

 * [Official game website](http://www.3drealms.com/tv/index.html)
 * [Wikipedia](http://en.wikipedia.org/wiki/Terminal_Velocity_(video_game))