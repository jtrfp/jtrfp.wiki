*All information here is to my best knowledge, is is not proven by any official reference manual by [[Terminal Reality]].*

```cpp
namespace tr::pod
{
                        enum version
                        {
                                none = 0,
                                pod1 = 1,
                                pod2 = 2,
                                pod3 = 3,
                                pod4 = 4,
                                pod5 = 5,
                                pod6 = 6,
                                epd  = 7,
                                last = 8,
                        };

                        const std::pair<const char*, const char*> ident[last] =
                        {
                                {"NONE", "\0NONE"},
                                {"POD1", "\0POD1"},
                                {"POD2", "POD2\0"},
                                {"POD3", "POD3\0"},
                                {"POD4", "POD4\0"},
                                {"POD5", "POD5\0"},
                                {"POD6", "POD6\0"},
                                {"EPD" , "dtxe\0"}
                        };

                        enum version verify(const c8<4> magic)
                        {
                                for(int i = pod2; i < last; i++)
                                        if(strncmp(ident[i].second, &magic[0], 4) == 0)
                                                return (enum version)i;
                                return pod1;
                        }
};
```

Algorithms used are CRC-32/MPEG-2 or CRC-CCITT32 and ZIP deflate.
```sh
poly    : 0x04C11DB7
ref_in  : false
ref_out : false
xor_in  : 0xFFFFFFFF
xor_out : 0
```
Checksum ranges
```c
POD2 : offset=sizeof(ident)+sizeof(checksum) count=sizeof(file  )-offset
POD3 : offset=sizeof(ident)+sizeof(checksum) count=sizeof(header)-offset=280
POD4 : offset=sizeof(ident)+sizeof(checksum) count=sizeof(header)-offset
POD5 : offset=sizeof(ident)+sizeof(checksum) count=sizeof(header)-offset
EPD  : offset=sizeof(header)                 count=sizeof(file  )-offset
POD6 : offset=sizeof(header)                 count=sizeof(file  )-offset
POD1 : offset=sizeof(header)=4+80            count=sizeof(file  )-offset
```
Audit trail
```cpp
namespace tr::pod::audit
{
enum action : u32
{
	add = 0,
	rem = 1,
	chg = 2,
};
struct entry
{
	c8  user[32];
	u32 timestamp;
	enum action action;
	c8  path[256];
	i32 old_timestamp;
	u32 old_size;
	i32 new_timestamp;
	u32 new_size;
};
};
```
String manipulation
```cpp
namespace tr::pod::string
{
u32 ceil(u32 len)
{
        static const std::array<u32,12> sizes = { 4, 8, 12, 16, 32, 48, 64, 80, 96, 128, 256, 264 };
        std::array<u32,12>::const_iterator dst = sizes.begin();
        while(size > *dst) dst++;
        return *dst;
}

c8* fgets(u32 size, FILE* stream)
{
   if(size == 0)
       return nullptr;
   
   c8* dst = (c8*)calloc(ceil(size), 1);

   for(u32 i = 0; i < size; i++)
   {
       dst[i] = fgetc(stream);
       if(dst[i] == EOF)
          dst[i] = '\0';
       if(dst[i] == '\0')
          break;
   }
   if(strlen(dst) == 0)
   {
       free(dst);
       dst = nullptr;
   }
   return dst;
}

c8* ctime(const t32* time) 
{ 
        time_t t = (time_t)*time; 
        c8* dst = std::ctime(&t); 
        dst[strcspn(dst, "\n")] = '\0';
        return dst; 
}
};
```
Integral types
```cpp
using u64 = uint64_t;
using i64 = int64_t;
using s64 = signed int64_t;
using u32 = uint32_t;
using i32 = int32_t;
using s32 = signed int32_t;
using c8  = char;
using u8  = uint8_t;
using i8  = int8_t;
using s8  = signed int8_t;
using t32 = i32;
using t64 = i64;
```
## Status

**TODO**

Identify the missing fields in POD3-6 header