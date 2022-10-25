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
/* POD3 audit action enum */
enum pod_audit_entry_pod3_action_t
{
	POD3_AUDIT_ACTION_ADD    = 0,
	POD3_AUDIT_ACTION_REMOVE = 1,
	POD3_AUDIT_ACTION_CHANGE = 2,
	POD3_AUDIT_ACTION_SIZE   = 3,
};

/* POD3 header data structure */
typedef struct pod_header_pod3_s
{
	pod_char_t ident[POD_HEADER_IDENT_SIZE];
	pod_number_t checksum;
	pod_char_t comment[POD_HEADER_COMMENT_SIZE]; 
	pod_number_t file_count;
	pod_number_t audit_file_count;
	pod_number_t revision;
	pod_number_t priority;
	pod_char_t author[POD_HEADER_AUTHOR_SIZE];
	pod_char_t copyright[POD_HEADER_COPYRIGHT_SIZE];
	pod_number_t index_offset; /* 0x108 */
	pod_number_t pad10c;       /* 0x10c */
	pod_number_t size_index;   /* 0x110 */
	pod_number_t neutral_element;  /* 0x00000000 */ /* 0x114 */
	pod_number_t inverse_element;  /* 0xFFFFFFFF */ /* 0x118 */
	pod_number_t pad11c; /* 0xFFFFFFFF 0xD4009345 0x64B5C42D 0xA1FE0F74 */
	pod_number_t pad120; /* 0x120 */
	pod_number_t pad124; /* 0x124 */
} pod_header_pod3_t;

/* POD3 entry data structure */
typedef struct pod_entry_pod3_s {
	pod_number_t path_offset;
	pod_number_t size;
	pod_number_t offset;
	pod_number_t timestamp;
	pod_number_t checksum;
} pod_entry_pod3_t;

/* POD3 audit trail entry data structure */
typedef struct pod_audit_entry_pod3_s
{
	pod_char_t user[POD_STRING_32];
	pod_time_t timestamp;
	pod_number_t action;
	pod_char_t path[POD_STRING_256];
	pod_time_t old_timestamp;
	pod_number_t old_size;
	pod_time_t new_timestamp;
	pod_number_t new_size;
} pod_audit_entry_pod3_t;

```