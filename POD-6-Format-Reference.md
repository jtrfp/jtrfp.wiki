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
     u8*           contents;
     struct entry  entries[header.file_count];
     c8            path_data[header.size_index];
};
};
```