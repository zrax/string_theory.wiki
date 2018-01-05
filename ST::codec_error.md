# ST::codec_error

## Headers
~~~c++
#include <string_theory/exceptions>
~~~

## Inherits
- [std::runtime_error](http://en.cppreference.com/w/cpp/error/runtime_error)

## Public Functions

| Name | Summary |
|------|---------|
| [*(constructor)*](#ctor) | Constructor for ST::codec_error |

# Details

The `ST::codec_error` exception is thrown when an error occurs decoding a
[hex](ST::hex) or [base64](ST::base64) string from their respective codecs.


## Member Documentation

<a name="ctor"></a>
### ST::codec_error constructor
~~~c++
explicit codec_error(const char *message) noexcept
~~~

Sets the exception message (returned by `what()`) to `message`.
