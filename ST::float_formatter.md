# ST::float_formatter&lt;float_T&gt;

**Since** string_theory 3.0.

## Headers
~~~c++
#include <string_theory/format_numeric>
~~~

## Template Parameters

| Type | Description |
|------|-------------|
| `float_T` | Numeric type for formatting.  This must be a floating point type. |

## Public Functions

| Name | Summary |
|------|---------|
| [*(constructor)*](#ctor) | ST::float_formatter constructor |
| [format](#format) | Format a floating point value |
| [text](#text) | Retrieve a pointer to the formatted text |
| [size](#size) | Retrieve the size of the formatted text |

## Details

`ST::float_formatter` is a helper class for fast conversion of floating point
values to 7-bit ASCII text, analogous to [ST::uint_formatter](ST%3A%3Auint_formatter)
for unsigned integer types.  This is used internally by [ST::string](ST%3A%3Astring),
but the implementation used by [ST::format](ST%3A%3Aformat) is more sophisticated.

**Implementation detail** The formatting is currently performed by a call
to [snprintf](https://en.cppreference.com/w/cpp/io/c/fprintf) with a
restricted set of format parameters.  For more control over floating point
formatting, consider using [ST::format](ST%3A%3Aformat) instead.


## Member Documentation

<a name="ctor"></a>
### ST::float_formatter constructor

| Signature |
|-----------|
| <tt>float_formatter() **noexcept**</tt> |

Constructs an empty float_formatter.

**Since** string_theory 3.0.

------

<a name="format"></a>
### ST::float_formatter::format

| Signature |
|-----------|
| <tt>**void** format([float_T](#template-parameters) value, **char** format) **noexcept**</tt> |

Format the specified floating point value into this formatter object's
internal buffer.

The only supported format characters are `e`, `f`, `g`, `E`, `F`, and `G`,
which have the same meaning as in [snprintf](https://en.cppreference.com/w/cpp/io/c/fprintf)().

**Since** string_theory 3.0.

------

<a name="size"></a>
### ST::float_formatter::size

| Signature |
|-----------|
| <tt>[size_t](http://en.cppreference.com/w/cpp/types/size_t) size() **const** **noexcept**</tt> |

For `float_formatter` objects which contain a formatted value, this returns
the number of characters in the formatted text.

Calling `size()` on an empty `float_formatter` (i.e. before [format](#format)()
has been called) is undefined behavior.

**Since** string_theory 3.0.

**See also** [text](#text)()

------

<a name="text"></a>
### ST::float_formatter::text

| Signature |
|-----------|
| <tt>**const** **char** \*text() **const** **noexcept**</tt> |

For `float_formatter` objects which contain a formatted value, this returns
a pointer to the beginning of the formatted text.

Calling `text()` on an empty `float_formatter` will return an empty string.

**Since** string_theory 3.0.

**See also** [size](#size)()
