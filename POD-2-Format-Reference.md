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
    str_4 ident; /* always POD2 */
    u32 checksum;
    cmt comment;
    u32 file_count;
    u32 audit_file_count;
};
struct entry {
    u32 path_offset; /* relative to end of file->entries */
    u32 size;
    u32 offset;      /* relative to start of file */
    i32 timestamp;
    u32 checksum;
};
enum audit_action : num { 
    add = 0,  /*   0 / new */
    rem = 1,  /* old /   0 */
    chg = 2,  /* old / new */
    sze = 3,
};
struct audit_entry {
   str_32   user;
   i32      timestamp;
   u32      action;
   str_256  path;
   i32      old_timestamp;
   u32      old_size;
   i32      new_timestamp;
   u32      new_size;
};
struct file {
    struct hdr header;
    std::array<struct entry, header.file_count> entries;
    c8* path_data;
    u8* entry_data;
    std::array<struct audit_entry, header.audit_file_count> audit_trail;
};
};
```