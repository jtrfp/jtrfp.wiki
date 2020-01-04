*All information here is to my best knowledge, is is not proven by any official reference manual by Microsoft or [[Terminal Reality]].*

POD6 files are simple container files housing other files like textures or models. File extension is _pod_.

## Used in

 * [[Ghostbusters: The Video Game Remastered]]

## Description

The file starts with a *header block* of 4 bytes size. It gives the amount of files contained in this pod file. All the values are unsigned.
The file amount is calculated as follows:

```c
#define POD_HEADER_POD6_SIZE (POD_HEADER_IDENT_SIZE + \ 
                              POD_HEADER_FILE_COUNT_SIZE + \ 
                              POD_HEADER_VERSION_SIZE + \ 
                              POD_HEADER_INDEX_OFFSET_SIZE + \ 
                              POD_HEADER_SIZE_INDEX_SIZE)
```

```c
/* POD6 header data structure */
typedef struct pod_header_pod6_s
{
        pod_char_t ident[POD_HEADER_IDENT_SIZE];
        pod_number_t file_count;
        pod_number_t version;
        pod_number_t index_offset;
        pod_number_t size_index;
} pod_header_pod6_t;
```
```c
/* 24 bytes */ 
#define POD_DIR_ENTRY_POD6_SIZE (POD_DIR_ENTRY_PATH_OFFSET_SIZE + \ 
                                 POD_DIR_ENTRY_SIZE_SIZE + \ 
                                 POD_DIR_ENTRY_OFFSET_SIZE + \ 
                                 POD_DIR_ENTRY_UNCOMPRESSED_SIZE + \ 
                                 POD_DIR_ENTRY_COMPRESSION_LEVEL_SIZE + \ 
                                 POD_DIR_ENTRY_ZERO_SIZE) 
```
```c
/* POD6 entry data structure */
typedef struct pod6_entry_s {
        pod_number_t path_offset; /* names = &(SEEK_SET + name_offset + header.names_offset] */
        pod_number_t size;
        pod_number_t offset;
        pod_number_t uncompressed;
        pod_number_t compression_level;
        pod_number_t zero;
} pod6_entry_t;


```
```c
numFiles = header[0] + header[1] * 2^8 + header[2] * 2^16 + header[3] * 2^24
```

```c
fileSize[i] = file[i][32] + file[i][33] * 2^8 + file[i][34] * 2^16 + file[i][35] * 2^24
```

Example: the first file (`i = 0`) in MTM2 crazy98.pod is `ART\BACKHOE.ACT` with size 768 bytes.

After those there is the *contents block*. It contains `numFiles` *content blocks* of size `fileSize[i]`.

## Structure

The POD file structure is as follows:

```c
header
comment
files
contents
```

With decomposition:

```c
files = file[0] ... file[numFiles - 1]
file[i] = filePath[i], fileSize[i], unknows
filePath[i] = file[i][0] ... file[i][31]
fileSize[i] = file[i][32] ... file[i][35]
contents = content[0] ... content[numFiles - 1]
```

With variables:

```c
header: size (calculation see above) of length 4
comment: ASCII string of length 80
filePath[i]: ASCII string of length 32
fileSize[i]: size (calculation see above) of length 4
content[i]: binary data of length fileSize[i]
```