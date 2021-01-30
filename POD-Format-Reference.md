*All information here is to my best knowledge, is is not proven by any official reference manual by [[Terminal Reality]].*

POD files are simple container files housing other files like textures or models. File extension is _pod_.

There are various versions of the POD files. There are not compatible with each other. Each version can be identified by the first 4 bytes of the file.

Algorithms used are CRC-CCITT32 and ZIP deflate available at:
  * [libzip - http://github.com/nih-at/libzip/](http://github.com/nih-at/libzip/)
  * [libcrc - http://github.com/lammertb/libcrc/](http://github.com/lammertb/libcrc/)


  * file starts with *POD6* see [[POD6|Pod-6-Format-Reference]]
  * file starts with *POD5* see [[POD5|Pod-5-Format-Reference]]
  * file starts with *POD4* see [[POD4|Pod-4-Format-Reference]]
  * file starts with *POD3* see [[POD3|Pod-3-Format-Reference]]
  * file starts with *POD2* see [[POD2|Pod-2-Format-Reference]]
  * file starts with *dxte* see [[EPD|Epd-Format-Reference]]
  * else see [[POD1|Pod-1-Format-Reference]]

```c
/* standard main variable type sizes common to all POD file formats      */
typedef uint32_t                             pod_number_t
typedef int8_t                               pod_char_t
typedef uint8_t                              pod_byte_t
typedef __time32_t                           pod_time_t
typedef pod_char_t*                          pod_string_t
/* constants common to all POD file formats                              */
#define POD_NUMBER_SIZE                      (sizeof(pod_number_t))
#define POD_CHAR_SIZE                        (sizeof(pod_char_t))
#define POD_BYTE_SIZE                        (sizeof(pod_byte_t))
#define POD_TIME_SIZE                        (sizeof(pod_time_t))
#define POD_COMMENT_SIZE                     (80)
#define EPD_COMMENT_SIZE                     (256)
#define POD_HEADER_CHECKSUM_DEFAULT          0x44424247
#define POD_ENTRY_CHECKSUM_DEFAULT           0x20444542
#define POD_ENTRY_TIMESTAMP_DEFAULT          0x42494720
#define POD_HEADER_UNKNOWN10C_DEFAULT        0x58585858
#define POD_IDENT_SIZE                       POD_NUMBER_SIZE
```

```c
/* time_t convert functions */ 
time_t pod_time32_to_time(pod_time32_t t32) 
{ 
        return((time_t)t32); 
} 
 
time_t pod_time64_to_time(pod_time64_t t64) 
{ 
        return((time_t)t64); 
} 
pod_time32_t pod_time_to_time32(time_t t) 
{ 
        return((pod_time32_t)t); 
} 
 
pod_time64_t pod_time_to_time64(time_t t) 
{ 
        return((pod_time64_t)t); 
} 
 
pod_string_t pod_ctime(pod_time_t* time32) 
{ 
        time_t time = pod_time32_to_time(*time32); 
 
        char* str = ctime(&time); 
        str[strcspn(str, "\n")] = '\0'; 
 
        return  str; 
}
```

```c
typedef enum pod_ident_type_e = {
    POD1 = 0, POD2, POD3, POD4, POD5, POD6, EPD,
    POD_IDENT_TYPE_SIZE,
} pod_ident_type_t;

/* map pod ident type enum id to file magic ident null terminated string */
char POD_IDENT[ POD_IDENT_TYPE_SIZE ][ POD_IDENT_SIZE + 1 ] = { 
    "\0POD1", "POD2\0", "POD3\0", 
    "POD4\0", "POD5\0", "POD6\0", "dtxe\0"
};

typedef enum pod_string_size_e = {
    POD_STRING_4=4, POD_STRING_32=32, POD_STRING_64=64, POD_STRING_80=80,
    POD_STRING_128=128, POD_STRING_256=256, POD_STRING_264=264,
    POD_STRING_SIZE=7,
} pod_string_size_t;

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