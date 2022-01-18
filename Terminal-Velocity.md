*Terminal Velocity* was released in 1995. It was developed by [[Terminal Reality]] and published by 3D Realms. It is a science fiction flight simulator.

## Reference

Terminal Velocity uses the [[POD1 file format|Pod 1 Format Reference]] to store its data.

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

## More info

 * [Official game website](http://www.3drealms.com/tv/index.html)
 * [Wikipedia](http://en.wikipedia.org/wiki/Terminal_Velocity_(video_game))