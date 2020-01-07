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
enum pod_ident_type = { POD1 = 0, POD2, POD3, POD4, POD5, POD6, EPD, };    /* ident of POD format types     */
#define POD_IDENT_TYPE_SIZE                  (EPD + 1)                     /* number of POD format types    */
#define POD_IDENT_SIZE                       INT8_WIDTH * 4                /* file magic ident length       */

/* map pod ident type enum id to file magic ident null terminated string                                    */
char POD_IDENT[ POD_IDENT_TYPE_SIZE ][ POD_IDENT_SIZE + 1 ] =
{ 
    "\0POD1", "POD2\0", "POD3\0", 
    "POD4\0", "POD5\0", "POD6\0", "dtxe\0"
};

/* standard main variable type sizes common to all POD file formats                                          */
typedef uint32_t                             pod_number_t                  /* standard number type           */
typedef int8_t                               pod_char_t                    /* standard character type        */
/* constants common to all POD file formats                                                                  */
#define POD_NUMBER_SIZE                      (sizeof(pod_number_t)         /* length of a numerical entry    */
#define POD_COMMENT_SIZE                     (sizeof(pod_char_t) * 80)     /* comment length of POD format   */
#define EPD_COMMENT_SIZE                     (UINT8_MAX + 1)               /* comment length of EPD format   */
#define POD_HEADER_CHECKSUM_DEFAULT          0x44424247                    /* default checksum of POD file   */
#define POD_ENTRY_CHECKSUM_DEFAULT           0x20444542                    /* default checksum of POD entry  */
#define POD_ENTRY_TIMESTAMP_DEFAULT          0x42494720                    /* default timestamp of POD entry */
#define POD_HEADER_UNKNOWN10C_DEFAULT        0x58585858                    /* default value of unknown10c    */