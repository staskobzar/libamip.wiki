libamip is a simple library for creating and parsing AMI (Asterisk Manager Interface) packets.

More information about AMI:
* https://wiki.asterisk.org/wiki/display/AST/AMI+Examples
* https://wiki.asterisk.org/wiki/display/AST/AMI+v2+Specification
* https://www.voip-info.org/wiki-Asterisk+manager+API

libamip provides API for creating and parsing AMI packets:

* [Creating AMI packets](https://github.com/staskobzar/libamip/wiki/02-Create-AMI-packets)
* [Parsing AMI packets](https://github.com/staskobzar/libamip/wiki/03-Parse-AMI-packets)

AMI packet is implemented as linked list of headers and represented as structure AMIPack:
```C
typedef struct AMIPacket_ {

  int             size;   /*!< Number of headers. */

  size_t          length; /*!< Total length of all headers as string. */

  enum pack_type  type;   /*!< AMI packet type: Action, Event etc. */

  AMIHeader       *head;  /*!< Linked list head pointer to AMI header. */
  AMIHeader       *tail;  /*!< Linked list tail pointer to AMI header. */

} AMIPacket;
```

AMI header has simple structure of type "**Header: Value\r\n**" and represented with structure AMIHeader:
```C
typedef struct AMIHeader_ {

  enum header_type    type;  /*!< AMI Header type. */

  struct str         *name;  /*!< AMI header name as string. */
  struct str         *value; /*!< AMI header value as string. */

  struct AMIHeader_   *next; /*!< Next AMI header pointer. Linked list element. */

} AMIHeader;
```

AMI packet contains is of the following main types:
- Action   (_AMI_ACTION_)
- Event    (_AMI_EVENT_)
- Response (_AMI_RESPONSE_)
- Special type _AMI_UNKNOWN_ if anything else.

Additionally, libamip uses structure to facilitate strings manipulation:
```C
struct str {
  char    *buf; /*!< String buffer. */
  size_t  len;  /*!< String length. */
};
```

And two functions to create and destroy "struct str":
```C
struct str *str_set (const char *buf);
void str_destroy (struct str *s);
```