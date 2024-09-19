*All information here is to my best knowledge, is is not proven by any official reference manual by [[Terminal Reality]].*

POD3 files are simple container files housing other files like textures or models. File extension is _pod_.

## Used in

 * [[Fly! II|Fly 2]]
 * [[BloodRayne 1|BloodRayne-1]]
 * [[BloodRayne 2|BloodRayne-2]]
## Description

See [Git](https://github.com/jtrfp/jtrfp/blob/master/src/main/java/org/jtrfp/jtrfp/internal/pod/Pod3Loader.java) for details.

## Structure

```c
namespace tr::pod3 {
struct header
{
	str_4 ident;
	u32 checksum;
	cmt comment; 
	u32 entry_count;
	u32 audit_count;
	u32 revision;
	u32 priority;
	cmt author;
	cmt copyright;
	u32 entry_offset;
	u32 pad10c;
	u32 audit_offset;
	u32 neutral_element;  /* 0x00000000 - probably xor_out */
	u32 inverse_element;  /* 0xFFFFFFFF - probably initial */
	u32 pad11c;           /* 0xFFFFFFFF 0xD4009345 0x64B5C42D 0xA1FE0F74 */
};
struct entry {
        u32 path_offset;
	u32 size;
	u32 offset;
	i32 timestamp;
	u32 checksum;
};
struct file {
        struct hdr header;
        struct entry entries[header.entry_count];
        u8*    entry_data;
        c8*    path_data;
        struct audit_entry audit_entries[header.audit_count];
};
};
```