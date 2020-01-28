# ST::string_stream

## Headers
~~~c++
#include <string_theory/string_stream>
~~~

## Public Functions

| Name | Summary |
|------|---------|
| [*(constructor)*](#ctor) | ST::string_stream constructors |
| [*(destructor)*](#dtor) | ST::string_stream destructor |
| [operator=](#operator_eq) | Move assignment operator |
| [append](#append) | Directly append some text to the stream |
| [append_char](#append_char) | Append one or more copies of a character to the stream |
| [operator&lt;&lt;](#operator_shl) | Stream operator for various formattable types |
| [raw_buffer](#raw_buffer) | Retrieve the raw (unterminated) string data pointer |
| [size](#size) | Return the current size of the stream |
| [to_string](#to_string) | Convert the stream data to an `ST::string` |
| [truncate](#truncate) | Reset the stream's size and position to `0` |
| [erase](#erase) | Erase characters from the back of the stream |

## Details

`ST::string_stream` provides an efficient way to append text and numbers (with
limited formatting options) to a memory buffer.  The buffer will grow
automatically as more text is added.  If the data stored in the stream is short
enough, it will remain completely on the stack.

The string_stream is particularly useful for building strings incrementally
through various pieces that have some sort of logic or looping involved, as it
is much more efficient than adding strings with `operator+` or `operator+=`.

Example:

~~~c++
// Slow way -- allocates several "fit length" strings:
ST::string s1 = "There are " + ST::string::from_int(count) + " items in boxes (";
for (auto box : boxes)
    s1 += box + ", ";
s1 = s1.left(s1.size() - 2);  // Erase last comma
s1 += ")";

// Fast way, construct only one string.
ST::string_stream ss;
ss << "There are " << count << " items in boxes (";
for (auto box : boxes)
    ss << box << ", ";
s1.erase(2);  // Erase last comma
ss << ")";
ST::string s2 = ss.to_string();
~~~

Note that for more control over formatting, you should use [ST::format](ST%3A%3Aformat)
instead.  However, because ST::string_stream can take [ST::string](ST%3A%3Astring)
objects, it is possible to combine ST::format with ST::string_stream:

~~~c++
ST::string_stream ss;
ss << "Some fancy formatting " << ST::format("{<40x}", number);
~~~


## Member Documentation

<a name="ctor"></a>
### ST::string_stream constructors

| Signature |   |
|-----------|---|
| <tt>string_stream() **noexcept**</tt> | (1) |
| <tt>string_stream(*string_stream* &amp;&amp;move) **noexcept**</tt> | (2) |

1. Creates an empty stream (size() == `0`).
2. Moves the stream content from `move` into this string_stream.

Note that string_streams are not copyable.

**See also** [operator=](#operator_eq)()

------

<a name="dtor"></a>
### ST::string_stream destructor

| Signature |
|-----------|
| <tt>~string_stream() **noexcept**</tt> |

Destroys the string_stream, freeing any allocated memory.

------

<a name="append"></a>
### ST::string_stream::append

| Signature |
|-----------|
| <tt>*string_stream* &amp;append(**const char** \*data, [size_t](http://en.cppreference.com/w/cpp/types/size_t) size = [ST_AUTO_SIZE](ST%3A%3Abuffer#ST_AUTO_SIZE))</tt> |

Append the first `size` bytes of the string data from `data` to the end of
this stream.  If `size` is `ST_AUTO_SIZE`, then the length of `data` is
determined with `strlen`.

------

<a name="append_char"></a>
### ST::string_stream::append_char

| Signature |
|-----------|
| <tt>*string_stream* &amp;append(**char** ch, [size_t](http://en.cppreference.com/w/cpp/types/size_t) count = 1)</tt> |

Append `count` copies of the character `ch` to the end of this stream.

------

<a name="erase"></a>
### ST::string_stream::erase

| Signature |
|-----------|
| <tt>**void** erase([size_t](http://en.cppreference.com/w/cpp/types/size_t) count) **noexcept** |

Remove `count` bytes from the end of the stream.  If `count` is greater than
the current stream size, this will truncate the stream to `0` bytes.  This
will not cause a buffer reallocation, so it is essentially free to use.

**See also** [size](#size)(), [truncate](#truncate)()

------

<a name="operator_eq"></a>
### ST::string_stream::operator=

| Signature |
|-----------|
| <tt>*string_stream* &amp;**operator**=(*string_stream* &amp;&amp;move) **noexcept**</tt> |

Move operator.  Moves the string content from `move` into this string_stream.

**See also** [*(constructor)*](#ctor)

------

<a name="operator_shl"></a>
### ST::string_stream::operator&lt;&lt;

| Signature | Notes |
|-----------|-------|
| <tt>*string_stream* &amp;**operator**&lt;&lt;(**const char** \*text)</tt> | Expected to be encoded as UTF-8.  Must be nul-terminated. |
| <tt>*string_stream* &amp;**operator**&lt;&lt;(**const wchar_t** \*text)</tt> | Must be nul-terminated.<br /><br />**Since** string_theory 3.0 |
| <tt>*string_stream* &amp;**operator**&lt;&lt;(**const char8_t** \*text)</tt> | Must be nul-terminated.<br /><br />**Since** string_theory 3.0 |
| <tt>*string_stream* &amp;**operator**&lt;&lt;(**const char16_t** \*text)</tt> | Must be nul-terminated.<br /><br />**Since** string_theory 3.0 |
| <tt>*string_stream* &amp;**operator**&lt;&lt;(**const char32_t** \*text)</tt> | Must be nul-terminated.<br /><br />**Since** string_theory 3.0 |
| <tt>*string_stream* &amp;**operator**&lt;&lt;(**int** num)</tt> | |
| <tt>*string_stream* &amp;**operator**&lt;&lt;(**unsigned int** num)</tt> | |
| <tt>*string_stream* &amp;**operator**&lt;&lt;(**long** num)</tt> | |
| <tt>*string_stream* &amp;**operator**&lt;&lt;(**unsigned long** num)</tt> | |
| <tt>*string_stream* &amp;**operator**&lt;&lt;(**long long** num)</tt> | |
| <tt>*string_stream* &amp;**operator**&lt;&lt;(**unsigned long long** num)</tt> | |
| <tt>*string_stream* &amp;**operator**&lt;&lt;(**float** num)</tt> | |
| <tt>*string_stream* &amp;**operator**&lt;&lt;(**double** num)</tt> | |
| <tt>*string_stream* &amp;**operator**&lt;&lt;(**char** ch)</tt> | 7-bit ASCII character or UTF-8 code point |
| <tt>*string_stream* &amp;**operator**&lt;&lt;(**signed char** ch) = **delete**</tt> | Disabled to to potential type aliasing.  Cast to `int` instead.<br /><br />**Since** string_theory 3.0 |
| <tt>*string_stream* &amp;**operator**&lt;&lt;(**unsigned char** ch) = **delete**</tt> | Disabled to to potential type aliasing.  Cast to `unsigned int` instead.<br /><br />**Since** string_theory 3.0 |
| <tt>*string_stream* &amp;**operator**&lt;&lt;(**const** [ST::string](ST%3A%3Astring) &amp;text)</tt> | |
| <tt>*string_stream* &amp;**operator**&lt;&lt;(**const** [std::string](http://en.cppreference.com/w/cpp/string/basic_string) &amp;text) | Expected to be encoded as UTF-8<br /><br />**Since** string_theory 3.0 |
| <tt>*string_stream* &amp;**operator**&lt;&lt;(**const** [std::wstring](http://en.cppreference.com/w/cpp/string/basic_string) &amp;text) | **Since** string_theory 3.0 |
| <tt>*string_stream* &amp;**operator**&lt;&lt;(**const** [std::u8string](http://en.cppreference.com/w/cpp/string/basic_string) &amp;text) | **Since** string_theory 3.0 |
| <tt>*string_stream* &amp;**operator**&lt;&lt;(**const** [std::u16string](http://en.cppreference.com/w/cpp/string/basic_string) &amp;text) | **Since** string_theory 3.0 |
| <tt>*string_stream* &amp;**operator**&lt;&lt;(**const** [std::u32string](http://en.cppreference.com/w/cpp/string/basic_string) &amp;text) | **Since** string_theory 3.0 |
| <tt>*string_stream* &amp;**operator**&lt;&lt;(**const** [std::filesystem::path](http://en.cppreference.com/w/cpp/filesystem/path) &amp;path) | **Since** string_theory 3.0 |
| <tt>*string_stream* &amp;**operator**&lt;&lt;(**const** [std::string_view](http://en.cppreference.com/w/cpp/string/basic_string_view) &amp;text) | Expected to be encoded as UTF-8<br /><br />**Since** string_theory 3.0 |
| <tt>*string_stream* &amp;**operator**&lt;&lt;(**const** [std::wstring_view](http://en.cppreference.com/w/cpp/string/basic_string_view) &amp;text) | **Since** string_theory 3.0 |
| <tt>*string_stream* &amp;**operator**&lt;&lt;(**const** [std::u8string_view](http://en.cppreference.com/w/cpp/string/basic_string_view) &amp;text) | **Since** string_theory 3.0 |
| <tt>*string_stream* &amp;**operator**&lt;&lt;(**const** [std::u16string_view](http://en.cppreference.com/w/cpp/string/basic_string_view) &amp;text) | **Since** string_theory 3.0 |
| <tt>*string_stream* &amp;**operator**&lt;&lt;(**const** [std::u32string_view](http://en.cppreference.com/w/cpp/string/basic_string_view) &amp;text) | **Since** string_theory 3.0 |

Append a UTF-8 representation of the object to the end of this stream.
`ST::string_stream` is designed to be *fast*, so it does not support the
formatting options of `ST::format` nor any I/O manipulators like those used
by `std::stringstream`.

Numeric types are formatted in signed decimal notation, and floating point
values are formatted as if by printf's `%g` format specifier.  For more
advanced formatting, you can use `ST::format` and append the result to the
string_stream:

~~~c++
ST::string_stream ss;
ss << "Unformatted: " << 42 << "\n";
ss << "Formatted: " << ST::format("{#x}", 42) << "\n";
~~~

**Changed in 3.0:**  Added the `std::*string`, `std::*string_view`, and
`std::filesystem::path` overloads.  Added C-style string overloads for
non `const char *` string types.  Removed single `char` overload.

------

<a name="raw_buffer"></a>
### ST::string_stream::raw_buffer

| Signature |
|-----------|
| <tt>**const char** \*raw_buffer() **const** **noexcept**</tt> |

Return a pointer to the beginning of the stream data.  Note that this buffer
is NOT nul-terminated, so it should not be used directly in functions that
expect C-style strings.

**See also** [size](#size)(), [to_string](#to_string)()

------

<a name="size"></a>
### ST::string_stream::size

| Signature |
|-----------|
| <tt>[size_t](http://en.cppreference.com/w/cpp/types/size_t) size() **const** **noexcept**</tt> |

Returns the size of the data currently stored in the stream, in bytes.

**See also** [raw_buffer](#raw_buffer)()

------

<a name="to_string"></a>
### ST::string_stream::to_string

| Signature |
|-----------|
| ~~<tt>[ST::string](ST%3A%3Astring) to_string(**bool** utf8_encoded = **true**, [ST::utf_validation_t](ST%3A%3Autf_conversion#utf_validation_t) validation = [ST::assert_validity](ST%3A%3Autf_conversion#utf_validation_t)) **const**</tt>~~<br /><tt>[ST::string](ST%3A%3Astring) to_string(**bool** utf8_encoded = **true**, [ST::utf_validation_t](ST%3A%3Autf_conversion#utf_validation_t) validation = [ST_DEFAULT_VALIDATION](ST%3A%3Autf_conversion#ST_DEFAULT_VALIDATION)) **const**</tt> |

Construct an [ST::string](ST%3A%3Astring) object from the string data.  This will
return a copy of the data in the string (properly nul-terminated), so you can
continue to manipulate the string_stream after creating a string.

If `utf8_encoded` is `true`, the data in the stream is converted with
[ST::string::from_utf8](ST%3A%3Astring#from_utf8) with the specified
`validation`.  If `false`, the data is converted as Latin-1 with
[ST::string::from_latin_1](ST%3A%3Astring#from_latin_1), and `validation` is
ignored.

**Changed in 3.0:** The default value for the `validation` parameter is
changed to `ST_DEFAULT_VALIDATION`

**See also** [raw_buffer](#raw_buffer)()

------

<a name="truncate"></a>
### ST::string_stream::truncate

| Signature |
|-----------|
| <tt>**void** truncate([size_t](http://en.cppreference.com/w/cpp/types/size_t) size = 0) **noexcept**</tt> |

This will reset the stream's size to `size`.  If `size` is greater than the
current stream size, this method does nothing.  It will not reallocate its
internal buffer, so this may be useful when building multiple strings using
the same string_stream object to construct multiple strings.

**See also** [size](#size)(), [erase](#erase)()
