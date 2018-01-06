# ST::unicode_error

## Headers
~~~c++
#include <string_theory/exceptions>
~~~

## Inherits
- [std::runtime_error](http://en.cppreference.com/w/cpp/error/runtime_error)

## Public Functions

| Name | Summary |
|------|---------|
| [*(constructor)*](#ctor) | ST::unicode_error constructor |

# Details

The `ST::unicode_error` exception is thrown when an error occurs during string
data conversions when using the [ST::check_validity](ST%3A%3Astring#utf_validation_t)
validation option.  This exception can be caught to report invalid data to
the user, or retry the conversion from Latin-1, for example.


## Member Documentation

<a name="ctor"></a>
### ST::unicode_error constructor

| Signature |
|-----------|
| <tt>**explicit** unicode_error(**const char** \*message) **noexcept**</tt> |

Sets the exception message (returned by `what()`) to `message`.