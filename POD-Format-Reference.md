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


Algorithms used are CRC-32/MPEG2 or CRC-CCITT32 and ZIP deflate.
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
POD3 : offset=sizeof(ident)+sizeof(checksum) count=sizeof(header)-offset
POD6 : offset=sizeof(header)                 count=sizeof(file  )-offset
EPD  : offset=sizeof(header)                 count=sizeof(file  )-offset
/* none existent checksum proposal */
POD1 : offset=sizeof(ident)                  count=sizeof(file  )-offset
```

Standard main variable type sizes common to all POD file

```

```c++
namespace tr
{
using number        = uint32_t;
using signed_number = int32_t;
using time          = signed_number;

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
  
char* pod_ctime(const int32_t* t32) 
{ 
        time_t time = (time_t)*t32; 
 
        char* str = ctime(&time); 
        str[strcspn(str, "\n")] = '\0'; 
 
        return  str; 
}
};
```
## Status

[[POD1|Pod-1-Format-Reference]] format already well known and documented

[[POD2|Pod-2-Format-Reference]] format completely analyzed and structure documented in C pseudo code

[[POD3|Pod-3-Format-Reference]] format doc is missing two pod_number_t fields 

[[POD4|Pod-4-Format-Reference]] format doc is missing two pod_number_t fields

[[POD5|Pod-5-Format-Reference]] format doc is missing two pod_number_t fields

[[POD6|Pod-6-Format-Reference]] format doc is missing two pod_number_t fields

[[EPD|Epd-Format-Reference]] format already well known and documented

**TODO**

Identify the missing two pod_number_t fields in POD3-6 header