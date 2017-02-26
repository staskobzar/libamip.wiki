### AMI header as structure
To start creating AMI packet there is function 
```C 
AMIPacket *amipack_init ()
```
that creates AMIPack structure and allocates memory. 

To append header to a new AMI packet, there is function 
```C
int amipack_append (AMIPacket *pack, enum header_type hdr_type, const char *hdr_value)
```
which will create new AMIHeader and append it to the list of headers.

Number of headers in AMIPack can be checked with macro:
```C
amipack_size (AMIPack *pack)
```

To find value of a header of AMI packet, there is function:
```C
struct str *amiheader_value (AMIPacket *pack, enum header_type type)
```
This function will return string value if header is found or NULL.

Similar function that looks for header value but by header name:
```C
struct str *amiheader_value_by_hdr_name (AMIPacket *pack, const char *header_name)
```

### To string
To convert AMIPack to string, for example to send to Asterisk, there is function:
```C
struct str *amipack_to_str (AMIPacket *pack)
```

### Destroy packet
To destroy AMIPack structure and free allocated memory, there is function:
```C
void amipack_destroy (AMIPacket *pack)
```