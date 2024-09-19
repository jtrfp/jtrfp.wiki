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
namespace tr::pod2 {
struct hdr {
    c8 ident[4]; /* always POD2 */
    u32 checksum;
    c8  comment[80];
    u32 entry_count;
    u32 audit_count;
};
struct entry {
    u32 path_offset; /* relative to end of file->entries */
    u32 size;
    u32 offset;      /* relative to start of file */
    t32 timestamp;
    u32 checksum;
};
struct file {
    struct hdr header;
    struct entry entries[header.entry_count];
    c8* path_data;
    u8* entry_data;
    struct audit_entry audit_entries[header.audit_count];
};
};
```