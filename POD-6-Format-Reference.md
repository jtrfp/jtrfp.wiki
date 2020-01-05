*All information here is to my best knowledge, is is not proven by any official reference manual by Microsoft or [[Terminal Reality]].*

POD6 files are simple container files housing other files like textures or models. File extension is _pod_.

## Used in

 * [[Ghostbusters: The Video Game Remastered]]

## Description

The file starts with a *header block* of 4 bytes size. It gives the amount of files contained in this pod file. 

```c
/* 20 bytes */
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
        pod_number_t path_offset;
        pod_number_t size;
        pod_number_t offset;
        pod_number_t uncompressed;
        pod_number_t compression_level;
        pod_number_t zero;
} pod6_entry_t;


```
```c
fseek(file, header.index_offset + (index * POD6_DIR_ENTRY_SIZE), SEEK_SET);
fread(&entries[index], POD_NUMBER_SIZE, POD6_DIR_ENTRY_SIZE/POD_NUMER_SIZE, file); 
fseek(file, header.index_offset + (header.file_count * POD6_DIR_ENTRY_SIZE) + entry.path_offset, SEEK_SET);
fread(filenames, POD_CHAR_SIZE, header.size_index, file);
```
## Structure

The POD file structure is as follows:

```c
header
files
/* header.index_offset */ pod6_entry_t entries[header.file_count];
/* entry.path_offset   */ pod_char_t filenames[header.size_index];
```
filenames is structured as an array of null-terminated strings with
length 32, 64, 80 or 256 characters auto fi with nullupto
next maximum size.
