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
| Signature |   |
|-----------|---|
| ~~<tt>**template** &lt;**typename**... args_T&gt;</tt><br /><tt>[ST::string](ST%3A%3Astring) ST::format(**const char** \*fmt_str, args_T ...args)~~<br /><tt>**template** &lt;**typename**... args_T&gt;</tt><br /><tt>[ST::string](ST%3A%3Astring) ST::format(**const char** \*fmt_str, args_T &&...args) | (1) |
| ~~<tt>**template** &lt;**typename**... args_T&gt;</tt><br /><tt>[ST::string](ST%3A%3Astring) ST::format([ST::utf_validation_t](ST%3A%3Autf_conversion#utf_validation_t) validation, **const char** \*fmt_str, args_T ...args)</tt>~~<br /><tt>**template** &lt;**typename**... args_T&gt;</tt><br /><tt>[ST::string](ST%3A%3Astring) ST::format([ST::utf_validation_t](ST%3A%3Autf_conversion#utf_validation_t) validation, **const char** \*fmt_str, args_T &&...args)</tt> | (2) |

Creates a formatted [ST::string](ST%3A%3Astring) object with the specified
formatting and data.

1. This function assumes UTF-8 and uses the default verification
   (specified by [ST_DEFAULT_VALIDATION](ST%3A%3Autf_conversion#ST_DEFAULT_VALIDATION))
   to check the resulting string data.
2. This function assumes UTF-8 and uses the `validation` parameter to control
   how the resulting string data is validated.

**Changed in 3.0:**  The arguments in `args` are now forwarded to reduce copying.

------

<a name="format_latin_1"></a>
### ST::format_latin_1
| Signature |
|-----------|
| ~~<tt>**template** &lt;**typename**... args_T&gt;</tt><br /><tt>[ST::string](ST%3A%3Astring) ST::format_latin_1(**const char** \*fmt_str, args_T ...args)</tt>~~<br /><tt>**template** &lt;**typename**... args_T&gt;</tt><br /><tt>[ST::string](ST%3A%3Astring) ST::format_latin_1(**const char** \*fmt_str, args_T &&...args)</tt> |

Creates a formatted [ST::string](ST%3A%3Astring) object with the specified
formatting and data.  This function assumes Latin-1 data, which means that
no validation is done on the input.

**Changed in 3.0:**  The arguments in `args` are now forwarded to reduce copying.

------

<a name="operator_stfmt"></a>
### ST::literals::operator"" _stfmt

~~~c++
using namespace ST::literals;
~~~

| Signature |
|-----------|
| <tt>*opaque-type* **operator**"" _stfmt(**const char** \*fmt_str, [size_t](http://en.cppreference.com/w/cpp/types/size_t) size)</tt> |

User-defined literal operator to invoke `ST::format` on a literal string.
The returned object is opaque, but provides an `operator()` overload to
conveniently invoke `ST::format`.

~~~c++
auto str = "The answer is {}"_stfmt(42);

// Equivalent to:
auto str = ST::format("The answer is {}", 42);
~~~

**Since:** string_theory 3.0.
