# ST::format

## Headers
~~~c++
#include <string_theory/format>
~~~

## Public Functions

| Name | Summary |
|------|---------|
| [ST::format](#format) | Format a UTF-8 `ST::string` from type-safe parameters |
| [ST::format_latin_1](#format_latin_1) | Format a Latin-1 `ST::string` from type-safe parameters |


## Function Documentation

<a name="format"></a>
### ST::format
~~~c++
namespace ST
{
    template <typename... args_T>
    string format(const char *fmt_str, args_T ...args)              // [1]

    template <typename... args_T>
    string format(utf_validation_t validation, const char *fmt_str,
                  args_T ...args)                                   // [2]
}
~~~

Creates a formatted [ST::string](ST::string) object with the specified
formatting and data.

1. This function assumes UTF-8 and uses the default verification
   (specified by [ST_DEFAULT_VALIDATION](ST::string#ST_DEFAULT_VALIDATION))
   to check the resulting string data.
2. This function assumes UTF-8 and uses the `validation` parameter to control
   how the resulting string data is validated.

------

<a name="format_latin_1"></a>
### ST::format_latin_1
~~~c++
namespace ST
{
    template <typename... args_T>
    string format_latin_1(const char *fmt_str, args_T ...args);
}
~~~

Creates a formatted [ST::string](ST::string) object with the specified
formatting and data.  This function assumes Latin-1 data, which means that
no validation is done on the input.