# ST::bad_format

**Since** string_theory 3.0.

## Headers
~~~c++
#include <string_theory/exceptions>
~~~

## Inherits
- [std::invalid_argument](http://en.cppreference.com/w/cpp/error/invalid_argument)

## Public Functions

| Name | Summary |
|------|---------|
| [*(constructor)*](#ctor) | Constructor for ST::bad_format |

# Details

The `ST::bad_format` exception is thrown when a format string passed to any of
the formatting functions (for example, [ST::format](ST%3A%3Aformat)) cannot be
parsed or does not conform to the supported format specifications.

**Since**: string_theory 3.0.


## Member Documentation

<a name="ctor"></a>
### ST::bad_format constructor

| Signature |
|-----------|
| <tt>**explicit** bad_format(**const char** \*message) **noexcept**</tt> |

Sets the exception message (returned by `what()`) to `message`.

**Since** string_theory 3.0.
