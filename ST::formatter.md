# string_theory formatter macros and definitions

## Headers
~~~c++
#include <string_theory/formatter>
~~~

## Macros

| Name | Summary |
|------|---------|
| [ST_DECL_FORMAT_TYPE](#ST_DECL_FORMAT_TYPE) | Forward-declare a formatter for a given type |
| [ST_FORMAT_TYPE](#ST_FORMAT_TYPE) | Declare and/or define a formatter for a given type |
| [ST_FORMAT_FORWARD](#ST_FORMAT_FORWARD) | Forward formatting to another formatter |
| [ST_INVOKE_FORMATTER](#ST_INVOKE_FORMATTER) | Invoke the formatter for a given type |

## Details

This header provides the necessary macros and types for defining custom formatters.
It must be included before any [ST_DECL_FORMAT_TYPE](#ST_DECL_FORMAT_TYPE) or
[ST_FORMAT_TYPE](#ST_FORMAT_TYPE) definitions are created, but the definitions must
not include `<string_theory/format>` or other consumers of the formatters until all
custom formatters are declared.

Formatters for the following types are provided with string_theory:

| Type | Comments |
|------|----------|
| <tt>**char**</tt> | Single 7-bit ASCII character |
| <tt>**wchar_t**</tt> | Single wide character |
| <tt>**signed char**</tt> | Treated as a numeric type by default |
| <tt>**unsigned char**</tt> | Treated as a numeric type by default |
| <tt>**short**</tt> | |
| <tt>**unsigned short**</tt> | |
| <tt>**int**</tt> | |
| <tt>**unsigned int**</tt> | |
| <tt>**long**</tt> | |
| <tt>**unsigned long**</tt> | |
| <tt>**long long**</tt> | |
| <tt>**unsigned long long**</tt> | |
| <tt>**float**</tt> | |
| <tt>**double**</tt> | |
| <tt>**bool**</tt> | Formats as the literal string `"true"` or `"false"` |
| <tt>**const char \***</tt> | |
| <tt>**const wchar_t \***</tt> | |
| <tt>[ST::string](ST%3A%3Astring)</tt> | |
| <tt>[std::complex](http://en.cppreference.com/w/cpp/numeric/complex)</tt> | **Since** string_theory 1.1 |
| <tt>[std::filesystem::path](http://en.cppreference.com/w/cpp/filesystem/path)</tt> | **Since** string_theory 1.1 |
| <tt>[std::string](http://en.cppreference.com/w/cpp/string/basic_string)</tt> | **Since** string_theory 1.1 |
| <tt>[std::string_view](http://en.cppreference.com/w/cpp/string/basic_string_view)</tt> | **Since** string_theory 2.0 |
| <tt>[std::wstring](http://en.cppreference.com/w/cpp/string/basic_string)</tt> | **Since** string_theory 1.1 |
| <tt>[std::wstring_view](http://en.cppreference.com/w/cpp/string/basic_string_view)</tt> | **Since** string_theory 2.0 |

For details on creating custom formatters, see the
[Custom formatter example](Getting-Started#custom-formatter).

## Macro Documentation

<a name="ST_DECL_FORMAT_TYPE"></a>
### ST_DECL_FORMAT_TYPE(type_T)
~~~c++
#define ST_DECL_FORMAT_TYPE(type_T) ...
~~~

Forward-declare a custom formatter.  Note that this macro should be in the
include chain AFTER `&lt;string_theory/formatter&gt;` is included, but BEFORE
any format implementations (like `&lt;string_theory/format`) are included.
However, it only needs to appear in the include chain if a caller needs to
format the specified `type_T`.

**See also** [ST_FORMAT_TYPE](#ST_FORMAT_TYPE)(type_T)

------

<a name="ST_FORMAT_FORWARD"></a>
### ST_FORMAT_FORWARD
~~~c++
#define ST_FORMAT_FORWARD(fwd_value) ...
~~~

Forward a value to another formatter.  Note that the type of `fwd_value` must
resolve to only one formatter, so a cast may be needed.

**Example**
~~~c++
ST_FORMAT_TYPE(const my_type &)
{
    // Assumes my_type::to_string() resolves to a string type we can format
    ST_FORMAT_FORWARD(value.to_string());
}
~~~

------

<a name="ST_FORMAT_TYPE"></a>
### ST_FORMAT_TYPE
~~~c++
#define ST_FORMAT_TYPE(type_T) ...
~~~

Provides the necessary function header for implementing a custom formatter for
the type `type_T`.  Note that `type_T` should be a fully specified type, but
should not include the variable name.

When writing a custom formatter using this header, the following parameters
are available for use:
- <tt>**const** [ST::format_spec](ST%3A%3Aformat_spec) &amp;format</tt>:  The
  format spec to be used for formatting the object.
- <tt>[ST::format_writer](ST%3A%3Aformat_writer) &amp;output</tt>:  The output
  object for writing formatted text data.
- <tt>*type_T* value</tt>:  The value object to format.

If this macro is used in a source file, there should be a matching
[ST_DECL_FORMAT_TYPE](#ST_DECL_FORMAT_TYPE)(type_T) in a header somewhere
in order for it to be used by format engines.  Alternatively, if you wish to
declare the whole formatter in a header, this can be used directly with the
`inline` specifier.

**See also** [ST_DECL_FORMAT_TYPE](#ST_DECL_FORMAT_TYPE)(),
[Custom formatter example](Getting-Started#custom-formatter)

------

<a name="ST_INVOKE_FORMATTER"></a>
### ST_INVOKE_FORMATTER
~~~c++
#define ST_INVOKE_FORMATTER(format, output, value) ...
~~~

This macro should be called by custom format engines to invoke the formatter
for a given object.  It evaluates to the function call defined by either
[ST_DECL_FORMAT_TYPE](#ST_DECL_FORMAT_TYPE)() or [ST_FORMAT_TYPE](#ST_FORMAT_TYPE)().