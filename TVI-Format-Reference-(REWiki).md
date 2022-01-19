### .TVI
...are headerless video files with fixed resolution (320x120), framerate (15 fps), sample rate (11025 Hz) and bit depth (8-bit). TVI has the following structure:

![TVI struct](https://raw.githubusercontent.com/wiki/jtrfp/jtrfp/images/TV_TVIstruct.png)

The entry `content_start` equals `num_frames * 4 + 4`. It's the offset to the first audio chunk. Next is an `array of offset-entries` for every frame. The audio stream is split into chunks of 11026 bytes, except the first chunk which is 22051 bytes long. Every chunk starts with a 4-byte length entry followed by the block identifier (1 byte) that is always `03 for audio` chunks. Because the stream is played back with 11 kHz, the audio chunks are exactly one second long (the first chunk is 2 seconds). The audio data is uncompressed PCM (8-bit unsigned).

The video stream is split into 15-frame-chunks where every 15th frame starts with an audio chunk. In this case, the frame offset is calculated by adding the length of the current audio chunk to the frame offset. Every frame starts with a 4-byte length entry. The frames use the same palette as the rest of the game and are compressed in the following way: Each frame is split into 600 blocks of 8x8 pixels. Their first byte is the type, which determines the block's structure:
* 00 - (empty block) Screen pixels are not updated.
* 02 - (pixel block) Possible values are:
** FF x y - fill x pixels of block with color y (x <= 64)
** anything else - single pixel
* 04 - (compressed block) Always followed by a sequence of 32 bytes. The first 8 are the colors used in the block. The other 24 describe the arrangement of these colors in the block using the following method. Every row (8 pixels) is stored on 3 bytes. The pixels are read by taking the bit corresponding to the column from each byte and combining them together (by shifting each value according to which of the 3 bytes it was read from) to form an index into the previously defined list of colors. The columns are stored in big-endian, so the most significant bit is the leftmost pixel.