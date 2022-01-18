*Fury3* was released in 1995 as a sequel to [[Terminal Velocity]]. It was developed by [[Terminal Reality]] and published by Microsoft. It is a science fiction flight simulator.

*REWiki:* Fury3 stores its data files in .POD containers, which are a simple way of storing an entire directory structure, including paths. Only 2 .POD files are provided, STARTUP.POD and DISK.POD (floppy disk version) or CDROM.POD (CD version). An arbitrary number of PODs can be mounted by creating a file named POD.INI, which contains the number of PODs followed by the filenames. The game can be forced to use only external files by just writing a "0" in the POD.INI file. If a specified file does not exist, the game '''will''' crash. Most files are in plain text format (strings). So it's easy to change settings or even create completely new maps/missions. Every other file is mostly a table of 8-bit values (see below). You can run Terminal Velocity completely in the Fury³ environment and vice versa. But the Fury³ environment (although a win32 Application) is worse than Terminal Velocity's. 

All positions, angles, distances etc. are given in signed 32-bit integers. The terrain is a grid - 256x256 squares in size - defined by an 8-bit heightmap. One terrain square is exactly 1048576 (2^20) units wide - the whole map is 268435456 units wide but the coordinates are shifted in the range from  -134217728 to 134217727. Angles are counted clockwise. 65535 units = 360 degrees. Negative values are possible of course. Speeds are given in 1048576 units per second.  

## Howto

### How to install under modern Windows Versions?

Simply copy the _fury3_ directory from the CD to your hard drive and run _fury3.exe_. (Worked fine under Windows XP and 7)

Under *Windows 7* you additionally need to enable compatibility mode for Windows XP on _fury3.exe_.

## Reference

Fury3 uses the [[POD1 file format|Pod 1 Format Reference]] to store its data.

## More info

 * [Wikipedia](http://en.wikipedia.org/wiki/Fury3)