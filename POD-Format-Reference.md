*All information here is to my best knowledge, is is not proven by any official reference manual by [[Terminal Reality]].*

POD files are simple container files housing other files like textures or models. File extension is _pod_.

There are various versions of the POD files. There are not compatible with each other. Each version can be identified by the first 4 bytes of the file.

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
typedef time_t                               pod_time_t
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
    POD_STRING_32=32, POD_STRING_64=64, POD_STRING_80=80,
    POD_STRING_128=128, POD_STRING_256=256, POD_STRING_264=264,
    POD_STRING_SIZE=6,
} pod_string_size_t;

typedfe enum pod_checksum_type_e = { 
    POD_CHECKSUM_FLETCHER=0,
    POD_CHECKSUM_ADLER=1,
    POD_CHECKSUM_INTERNET=2,
    POD_CHECKSUM_TYPE_SIZE=3,
} pod_checksum_type_t;

char POD_CHECKSUM_IDENT[POD_CHECKSUM_TYPE_SIZE][POD_STRING_32] = {
    "fletch", "mark", "jeffm",
};

```
* [Fletcher's checksum algorithm](https://en.wikipedia.org/wiki/Fletcher%27s_checksum)
* [Adler-32 checksum algorithm](https://en.wikipedia.org/wiki/Adler-32)
* [OpenHIP internet checksum algorithm](https://github.com/rektide/openhip/blob/master/src/include/win32/checksum.h)
## Status

**TODO**
Identify the compression and checksum algorithm used in different POD file format derivates.

