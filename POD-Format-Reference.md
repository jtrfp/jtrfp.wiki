*All information here is to my best knowledge, is is not proven by any official reference manual by [[Terminal Reality]].*

POD files are simple container files housing other files like textures or models. File extension is _pod_.

There are various versions of the POD files. They are are not compatible with each other. Each version can be identified by the first 4 bytes of the file.
  * file starts with *POD1* see [[POD1|Pod-1-Format-Reference]]
  * file starts with *POD6* see [[POD6|Pod-6-Format-Reference]]
  * file starts with *POD5* see [[POD5|Pod-5-Format-Reference]]
  * file starts with *POD4* see [[POD4|Pod-4-Format-Reference]]
  * file starts with *POD3* see [[POD3|Pod-3-Format-Reference]]
  * file starts with *POD2* see [[POD2|Pod-2-Format-Reference]]
  * file starts with *dxte* see [[EPD |Epd-Format-Reference]]


Algorithms used are CRC-32/MPEG-2 or CRC-CCITT32 and ZIP deflate.
```sh
poly    : 0x04C11DB7
ref_in  : false
ref_out : false
xor_in  : 0xFFFFFFFF
xor_out : 0
```
POD file format variants different checksum ranges

```c
POD2 : offset=sizeof(ident)+sizeof(checksum) count=sizeof(file  )-offset
POD3 : offset=sizeof(ident)+sizeof(checksum) count=sizeof(header)-offset=280
POD4 : offset=sizeof(ident)+sizeof(checksum) count=sizeof(header)-offset=280+80
POD5 : offset=sizeof(ident)+sizeof(checksum) count=sizeof(header)-offset=280+80
EPD  : offset=sizeof(header)                 count=sizeof(file  )-offset
POD6 : offset=sizeof(header)                 count=sizeof(file  )-offset
/* none existent checksum proposal */
POD1 : offset=sizeof(ident)                  count=sizeof(file  )-offset
```

Standard main variable type sizes common to all POD files

```c
namespace tr
{
using u32 = uint32_t;
using i32 = int32_t;
using c8  = char;
using u8  = uint8_t;
using i8  = int8_t;

template<size_t size>
using chr = std::array<char, size>;

using str_4   = chr<  4>;
using str_32  = chr< 32>;
using str_48  = chr< 48>;
using str_64  = chr< 64>;
using str_80  = chr< 80>;
using str_96  = chr< 96>;
using str_128 = chr<128>;
using str_256 = chr<256>;
using str_264 = chr<264>;
using cmt     = str_80;
using cmt_epd = str_256;

size_t pod_strlen_min(size_t len)
{
        std::array<size_t, 9> str_sze = { 4, 32, 48, 64, 80, 96, 128, 256, 264 };
        return std::upper_bound(str_sze.begin(), str_sze.end(), len);
}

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
	enum audit_action action;
	str_256 path;
	i32 old_timestamp;
	u32 old_size;
	i32 new_timestamp;
	u32 new_size;
};

c8* pod_ctime(const i32* t32) 
{ 
        time_t time = (time_t)*t32; 
 
        c8* str = ctime(&time); 
        str[strcspn(str, "\n")] = '\0'; 
 
        return  str; 
}
};
```
## Status

**TODO**

Identify the missing fields in POD3-6 header