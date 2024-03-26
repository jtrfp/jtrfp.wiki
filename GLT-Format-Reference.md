_This is a work in progress. Content is poorly tested and may change frequently._

GLT files are human-readable ASCII-encoded files, line-terminated with `0D 0A`, and consisting of a series of blocks. They have no labels in them. GLT files are found in Hellbender and their purpose is not yet known.

The first line is an integer specifying the number of blocks to follow.

Each block consists of the following lines:

||
|---|
|raw_file|
|raw_file|
|raw_file|
|int,int,int,int,boolean(?)|
|int,int,int|

Again, no separators or labels. Each raw file is in the style of ZLTE1ON.RAW, ZLTE1OFF.RAW, ZLTE2ON.RAW, Z3LTFF.RAW, etc.