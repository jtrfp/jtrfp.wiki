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
	u32 file_count;
	u32 audit_file_count;
	u32 revision;
	u32 priority;
	cmt author;
	cmt copyright;
	u32 index_offset; /* 0x108 */
	u32 pad10c;       /* 0x10c */
	u32 size_index;   /* 0x110 */
	u32 neutral_element;  /* 0x00000000 */ /* 0x114 */
	u32 inverse_element;  /* 0xFFFFFFFF */ /* 0x118 */
	u32 pad11c; /* 0xFFFFFFFF 0xD4009345 0x64B5C42D 0xA1FE0F74 */
	u32 pad120; /* 0x120 */
	u32 pad124; /* 0x124 */
};
struct entry {
        u32 path_offset;
	u32 size;
	u32 offset;
	i32 timestamp;
	u32 checksum;
};
enum audit_action : u32
{
	add = 0,
	rem = 1,
	chg = 2,
	sze = 3,
};
struct audit_entry {
	str_32 user;
	u32 timestamp;
	u32 action;
	str_256 path;
	i32 old_timestamp;
	u32 old_size;
	i32 new_timestamp;
	u32 new_size;
};
};
```