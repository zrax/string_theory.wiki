# string_theory hex codec

## Headers
~~~c++
#include <string_theory/codecs>
~~~

## Public Functions

| Name | Summary |
|------|---------|
| [ST::hex_encode](#hex_encode) | Encode a sequence of bytes as hex |
| [ST::hex_decode](#hex_decode) | Decode a hex string into a sequence of bytes |


## Function Documentation

<a name="hex_decode"></a>
### ST::hex_decode

| Signature |   |
|-----------|---|
| <tt>[ST::char_buffer](ST%3A%3Abuffer) ST::hex_decode(**const** [ST::string](ST%3A%3Astring) &amp;hex)</tt> | (1) |
| <tt>[ST_ssize_t](ST%3A%3Aconfig#public-types) ST::hex_decode(**const** [ST::string](ST%3A%3Astring) &amp;hex, **void** \*output, [size_t](http://en.cppreference.com/w/cpp/types/size_t) output_size) **noexcept**</tt> | (2) |

1. Decode the hexadecimal string (upper or lower case) in `hex` to a buffer.  If
   the input string contains invalid hex data, an
   [ST::codec_error](ST%3A%3Acodec_error) is thrown with a message indicating the
   type of failure.
2. If `output` is NULL, this function ignores `output_size` and returns the
   necessary size to store the entire decoded data from `hex`.  If the data
   in `hex` is not a multiple of two characters, this will return `-1` instead.
   However, no further checking of the input is done in this mode.
   
   If `output` is not NULL, this will convert the hexadecimal string data in `hex`
   (upper or lower case) and write it to `output`.  If `output_size` is too small
   for the entire conversion, or if any part of the conversion fails, this will
   return `-1` and `output` will be left in an indeterminate state.

------

<a name="hex_encode"></a>
### ST::hex_encode

| Signature |   |
|-----------|---|
| <tt>[ST::string](ST%3A%3Astring) ST::hex_encode(**const void** \*data, [size_t](http://en.cppreference.com/w/cpp/types/size_t) size)</tt> | (1) |
| <tt>[ST::string](ST%3A%3Astring) ST::hex_encode(**const** [ST::char_buffer](ST%3A%3Abuffer) &amp;data)</tt> | (2) |

1. Encode the first `size` bytes of `data` to a lower-case hexadecimal string
   representation.  If `size` is `0`, `data` may be NULL; otherwise, `data`
   must be non-NULL.
2. Encode all data stored in `data` to a lower-case hexadecimal string
   representation.