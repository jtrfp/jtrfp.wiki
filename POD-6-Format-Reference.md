*All information here is to my best knowledge, is is not proven by any official reference manual by Microsoft or [[Terminal Reality]].*

POD6 files are simple container files housing other files like textures or models. File extension is _pod_.

## Used in

 * [[Ghostbusters: The Video Game Remastered]]

## Description

```c
namespace tr::pod6 {
struct header {
        str_4 ident;
        u32 file_count;
        u32 version;
        u32 index_offset;
        u32 size_index;
};
struct entry {
        u32 path_offset;
        u32 size;
        u32 offset;
        u32 uncompressed;
        u32 compression_level;
        u32 zero;
};
struct file {
     struct header header;
     u8*           entry_data;
     std::array<entry,header.file_count> entries;
     std::array<c8,header.size_index>  path_data;
     std::array<struct audit_trail,header.audit_file_count> audit_trail; 
};
};
```