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
    num checksum;
    cmt comment;
    num file_count;
    num audit_file_count;
};
struct entry {
    num path_offset; /* relative to end of file->entries */
    num size;
    num offset;      /* relative to start of file */
    num timestamp;
    num checksum;
};
enum audit_action : num { 
    add = 0,  /*   0 / new */
    rem = 1,  /* old /   0 */
    chg = 2,  /* old / new */
    sze = 3,
};
struct audit_entry {
   str_32   user;
   tme      timestamp;
   num      action;
   str_256  path;
   tme      old_timestamp;
   num      old_size;
   tme      new_timestamp;
   tme      new_size;
};
struct file {
    struct hdr header;
    std::array<struct entry, header.file_count> entries;
    char* path_data;
    byte* entry_data;
    std::array<struct audit_entry, header.audit_file_count> audit_trail;
};
};
```