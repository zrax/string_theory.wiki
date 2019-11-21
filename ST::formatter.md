# string_theory formatter macros and definitions

## Headers
~~~c++
#include <string_theory/formatter>
~~~

## Macros

| Name | Summary |
|------|---------|
| [~~ST_DECL_FORMAT_TYPE~~](#ST_DECL_FORMAT_TYPE) | Forward-declare a formatter for a given type |
| [~~ST_FORMAT_TYPE~~](#ST_FORMAT_TYPE) | Declare and/or define a formatter for a given type |
| [~~ST_FORMAT_FORWARD~~](#ST_FORMAT_FORWARD) | Forward formatting to another formatter |
| [~~ST_INVOKE_FORMATTER~~](#ST_INVOKE_FORMATTER) | Invoke the formatter for a given type |

## Details

This header provides the built in formatters below, as well as the necessary
declarations and types for declaring custom formatters.

Formatters for the following types are provided with string_theory:

| Type | Comments |
|------|----------|
| <tt>**char**</tt> | Single 7-bit ASCII character.<br /><br />**Changed in 3.0:** Treated as numeric by default!  Use `{c}` to format as a character. |
| <tt>**char8_t**</tt> | Single UTF-8 code point. Treated as numeric by default!  Use `{c}` to format as a character.<br /><br />**Since** string_theory 3.0. |
| <tt>**char16_t**</tt> | Single UTF-16 code point. Treated as numeric by default!  Use `{c}` to format as a character.<br /><br />**Since** string_theory 3.0. |
| <tt>**char32_t**</tt> | Single UTF-32 code point. Treated as numeric by default!  Use `{c}` to format as a character.<br /><br />**Since** string_theory 3.0. |
| <tt>**wchar_t**</tt> | Single wide character.<br /><br />**Changed in 3.0:** Treated as numeric by default!  Use `{c}` to format as a character. |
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
| <tt>**const char8_t \***</tt> | **Since** string_theory 3.0 |
| <tt>**const char16_t \***</tt> | **Since** string_theory 3.0 |
| <tt>**const char32_t \***</tt> | **Since** string_theory 3.0 |
| <tt>**const wchar_t \***</tt> | |
| <tt>[ST::string](ST%3A%3Astring)</tt> | |
| <tt>[std::complex](http://en.cppreference.com/w/cpp/numeric/complex)</tt> | **Since** string_theory 1.1 |
| <tt>[std::filesystem::path](http://en.cppreference.com/w/cpp/filesystem/path)</tt> | **Since** string_theory 1.1 |
| <tt>[std::string](http://en.cppreference.com/w/cpp/string/basic_string)</tt> | **Since** string_theory 1.1 |
| <tt>[std::string_view](http://en.cppreference.com/w/cpp/string/basic_string_view)</tt> | **Since** string_theory 2.0 |
| <tt>[std::u8string](http://en.cppreference.com/w/cpp/string/basic_string)</tt> | **Since** string_theory 3.0 |
| <tt>[std::u8string_view](http://en.cppreference.com/w/cpp/string/basic_string_view)</tt> | **Since** string_theory 3.0 |
| <tt>[std::u16string](http://en.cppreference.com/w/cpp/string/basic_string)</tt> | **Since** string_theory 3.0 |
| <tt>[std::u16string_view](http://en.cppreference.com/w/cpp/string/basic_string_view)</tt> | **Since** string_theory 3.0 |
| <tt>[std::u32string](http://en.cppreference.com/w/cpp/string/basic_string)</tt> | **Since** string_theory 3.0 |
| <tt>[std::u32string_view](http://en.cppreference.com/w/cpp/string/basic_string_view)</tt> | **Since** string_theory 3.0 |
| <tt>[std::wstring](http://en.cppreference.com/w/cpp/string/basic_string)</tt> | **Since** string_theory 1.1 |
| <tt>[std::wstring_view](http://en.cppreference.com/w/cpp/string/basic_string_view)</tt> | **Since** string_theory 2.0 |

Note that as of string_theory 3.0, individual characters are treated as
numeric types by default, due to the potential for type aliasing in some
compilers or configurations.  In order to format a single character as a
character type, you must use the `{c}` format.  See the
[Format String Reference](Format-String-Reference) guide for details.

## Defining Custom Formatters

As of string_theory 3.0, formatters use argument dependent lookup, so they
do not need to live in the `ST` namespace.  To create a formatter, you
should define an overload for format_type matching the interface:

~~~c++
// Given a formattable object of type MyType
void format_type(const ST::format_spec &format, ST::format_writer &output,
                 MyType value)
{
    ...
}

// Another example, using a const reference
void format_type(const ST::format_spec &format, ST::format_writer &output,
                 const MyType &value)
{
    ...
}
~~~

The format function can also call other `format_type` overloads if necessary
to pass along formatting to another formatter.  Note that all formatters
provided by string_theory are in the `ST` namespace.

For an example of creating and using custom formatters, see the
[Custom formatter example](Getting-Started#custom-formatter).

## Macro Documentation

<a name="ST_DECL_FORMAT_TYPE"></a>
### ST_DECL_FORMAT_TYPE [deprecated]
~~~c++
#define ST_DECL_FORMAT_TYPE(type_T) \
    void format_type(const ST::format_spec &, ST::formwat_writer &, type_T)
~~~

**Note:** This is deprecated as of string_theory 3.0 and should not be used
in new code.  It is maintained for backwards compatibility, but may be
removed in a future release of string_theory.  Instead, you should define
a [format_type](#defining-custom-formatters) overload directly.

Forward-declare a custom formatter.

**Deprecated in** string_theory 3.0.

**See also** [Defining Custom Formatters](#defining-custom-formatters)

------

<a name="ST_FORMAT_FORWARD"></a>
### ST_FORMAT_FORWARD [deprecated]
~~~c++
#define ST_FORMAT_FORWARD(fwd_value) \
    format_type(format, output, (fwd_value))
~~~

**Note:** This is deprecated as of string_theory 3.0 and should not be used
in new code.  It is maintained for backwards compatibility, but may be
removed in a future release of string_theory.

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

**Deprecated in** string_theory 3.0.

**See also** [Defining Custom Formatters](#defining-custom-formatters)

------

<a name="ST_FORMAT_TYPE"></a>
### ST_FORMAT_TYPE [deprecated]
~~~c++
#define ST_FORMAT_TYPE(type_T) \
    void format_type(const ST::format_spec &format, ST::format_writer &output, type_T value)
~~~

**Note:** This is deprecated as of string_theory 3.0 and should not be used
in new code.  It is maintained for backwards compatibility, but may be
removed in a future release of string_theory.  Instead, you should define
a [format_type](#defining-custom-formatters) overload directly.

Declare or define a custom formatter with the specified parameters.

**Deprecated in** string_theory 3.0.

**See also** [Defining Custom Formatters](#defining-custom-formatters)

------

<a name="ST_INVOKE_FORMATTER"></a>
### ST_INVOKE_FORMATTER [deprecated]
~~~c++
#define ST_INVOKE_FORMATTER format_type
~~~

**Note:** This is deprecated as of string_theory 3.0 and should not be used
in new code.  It is maintained for backwards compatibility, but may be
removed in a future release of string_theory.

**Deprecated in** string_theory 3.0.

**See also** [Defining Custom Formatters](#defining-custom-formatters)
