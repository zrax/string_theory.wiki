# ST::conversion_result

## Headers
~~~c++
#include <string_theory/string>
~~~

## Public Functions

| Name | Summary |
|------|---------|
| [*(constructor)*](#ctor) | Constructor for conversion_result |
| [ok](#ok) | Return whether the conversion was successful |
| [full_match](#full_match) | Return whether the conversion matched the entire string |

# Details

The `ST::conversion_result` type stores the result of a conversion operation.
Specifically, this is used by the [ST::string](ST%3A%3Astring) numeric conversion
functions, in the variants that can report their result.


## Member Documentation

<a name="ctor"></a>
### ST::conversion_result constructor

| Signature |
|-----------|
| <tt>**explicit** conversion_result() **noexcept**</tt> |

Default constructor.  This will construct a result that has neither the [ok](#ok)
nor the [full_match](#full_match) status set.

------

<a name="full_match"></a>
### ST::conversion_result::full_match

| Signature |
|-----------|
| <tt>**bool** full_match() **const** **noexcept**</tt> |

Returns `true` if the entire string was matched.  This may be true if the
whole string was a valid number (in which case [ok](#ok)() will also be `true`),
or if the input string was empty (in which case [ok](#ok)() will be `false`).

------

<a name="ok"></a>
### ST::conversion_result::ok

| Signature |
|-----------|
| <tt>**bool** ok() **const** **noexcept** |

Returns `true` if the conversion was successful.  More specifically, this is
`true` if the conversion found one or more characters to convert from the
beginning of the string.