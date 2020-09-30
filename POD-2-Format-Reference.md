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
enum pod_audit_entry_pod2_action = { 
    POD2_AUDIT_ACTION_ADD   =0x00000000,
    POD2_AUDIT_ACTION_REMOVE=0x01000000,
    POD2_AUDIT_ACTION_CHANGE=0x02000000,
    POD2_AUDIT_ACTION_SIZE=3,
};

typedef struct pod_audit_entry_pod2_s {
   pod_char_t user[POD_STRING_32];
   pod_number_t user_checksum;
   pod_number_t user_action;
   pod_char_t path[POD_STRING_264];
   pod_number_t path_checksum;
   pod_number_t path_action;
} pod_audit_entry_pod2_t;
```

```c
typedef struct pod_file_pod2_s {
    pod_header_pod2_t header;
    pod_entry_pod2_t entries[header.file_count];
    pod_char_t* path_data;
    pod_byte_t* entry_data;
    pod_audit_entry_pod2_t audit_trail[header.audit_file_count];
} pod_file_pod2_t;
```