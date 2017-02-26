libamip uses [re2c](http://re2c.org) lexer to generate fast and reliable AMI packet parsing functionality.

Function to parse AMI message:
```C
AMIPacket *amiparse_pack (const char *pack_str)
```

It will parse the string "pack_str" and convert it to AMIPack object. If packet is not AMI or invalid, then will return NULL. 

When Asterisk send response, it can split it several TCP packets. In this situation it is handy to use function that can detect if the packet is complete and if not, receive next packet and compound it until end of packet (stanza) is found "\r\n\r\n":
```C
int amiparse_stanza (const char *packet, int size)
```
If received string looks like complete AMI packet, then this function will return _RV_SUCCESS_ (0), otherwise _RV_FAIL_.

There is another special AMI response, prompt. It received when client is connected. It different from standard AMI packet because it is terminated only with one CRLF ("\r\n") when standard packet is terminated with two CRLF.

Also, prompt tells which AMI version is used. There is function to parse prompt:
```C
int amiparse_prompt (const char *packet, AMIVer *version)
```

AMIVer structure contains of major, minor and patch members:
```C
typedef struct AMIVer_ {
  unsigned short major; /*!< major */
  unsigned short minor; /*!< minor */
  unsigned short patch; /*!< patch */
} AMIVer;
```
