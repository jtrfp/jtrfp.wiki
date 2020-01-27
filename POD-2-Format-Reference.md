*All information here is to my best knowledge, is is not proven by any official reference manual by [[Terminal Reality]].*

POD2 files are simple container files housing other files like textures or models. File extension is _pod_.

## Used in

* [[4x4 Evo 1]]
* [[4x4 Evo 2]]
* [[Blair Witch Volume 1: Rustin Parr|Blair Witch 1]]
* [[Nocturne]]

## Description

See [Git](https://github.com/jtrfp/jtrfp/blob/master/src/main/java/org/jtrfp/jtrfp/internal/pod/Pod2Loader.java) for details.

## Structure

```c
/* 96 bytes */
typedef struct pod_header_pod2_s {
    pod_char_t   ident[POD_IDENT_SIZE]; /* always POD2 */
    pod_number_t checksum;
    pod_char_t   comment[POD_COMMENT_SIZE];
    pod_number_t file_count;
    pod_number_t audit_file_count;
} pod_header_pod2_t;
```

```c
typedef struct pod_entry_pod2_s {
    pod_number_t path_offset;
    pod_number_t size;
    pod_number_t offset;
    pod_number_t timestamp;
    pod_number_t checksum;
} pod_entry_pod2_t;
```
```c
typedef struct pod_path_entry_pod2_s {
   pod_char_t ident[POD_STRING_32];
   pod_number_t ident_checksum;
   pod_number_t ident_flags;
   pod_char_t path[POD_STRING_264];
   pod_number_t path_checksum;
   pod_number_t path_flags;
} pod_path_entry_pod2_t;
```

```c
typedef struct pod_file_pod2_s {
    pod_header_pod2_t header;
    pod_entry_pod2_t entries[header.file_count];
    char* path_index;
    uint8_t* entry_data;
    pod_path_entry_pod2_t path_entry[header.file_count];
} pod_file_pod2_t;
```
Nocturne seems to contain two different variants of POD2
with different data layout and checksum format ADLER and
FLETCHER.