# ST::string

## Headers
~~~c++
#include <string_theory/string>
~~~

## Public Types

| Member Type | Definition |
|-------------|------------|
| `size_type` | <tt>[size_t](http://en.cppreference.com/w/cpp/types/size_t)</tt> |
| `difference_type` | <tt>[ptrdiff_t](http://en.cppreference.com/w/cpp/types/ptrdiff_t)</tt> |
| `value_type` | <tt>[ST::char_buffer::value_type](ST%3A%3Abuffer#public-types)</tt> |
| `const_pointer` | <tt>**const** value_type \*</tt> |
| `const_reference` | <tt>**const** value_type &amp;</tt> |
| `const_iterator` | <tt>[ST::char_buffer::const_iterator](ST%3A%3Abuffer#public-types)</tt> |
| `const_reverse_iterator` | <tt>[std::reverse_iterator](http://en.cppreference.com/w/cpp/iterator/reverse_iterator)&lt;const_iterator&gt;</tt> |

| Name | Summary |
|------|---------|
| [case_sensitivity_t](#case_sensitivity_t) | Enumeration for case sensitivity selection |

## Public Functions

| Name | Summary |
|------|---------|
| [*(constructor)*](#ctor) | ST::string constructors |
| [set](#set) | Set a string's content |
| [set_validated](#set_validated) | Set a string's content from pre-validated UTF-8 data |
| [operator=](#operator_eq) | Set a string's content with an overloaded `=` operator |
| [operator+=](#operator_pluseq) | Append additional content to a string |
| [c_str](#c_str) | Get a C-style string pointer to the string's internal UTF-8 data |
| [u8_str](#u8_str) | Get a C-style string pointer to the string's internal UTF-8 data |
| [data](#data) | Return a pointer to the string's internal UTF-8 data |
| [at](#at) | Return a reference to a specific byte in the string |
| [operator\[\]](#operator_index) | Return a reference to a specific byte in the string |
| [~~char_at~~](#char_at) | Return a specific byte in the string |
| [front](#front) | Return a reference to the first character in the string |
| [back](#back) | Return a reference to the last character in the string |
| [begin<br />cbegin](#begin) | Return an iterator to the front of the string |
| [end<br />cend](#end) | Return an iterator to the end of the string |
| [rbegin<br />crbegin](#rbegin) | Return a reverse iterator to the start of the string |
| [rend<br />crend](#rend) | Return a reverse iterator to the end of the string |
| [to_utf8](#to_utf8) | Get a ST::char_buffer copy of the string's UTF-8 data |
| [to_utf16](#to_utf16) | Convert a string to UTF-16 |
| [to_utf32](#to_utf32) | Convert a string to UTF-32 |
| [to_wchar](#to_wchar) | Convert a string to a platform's wchar_t buffer type |
| [to_latin_1](#to_latin_1) | Convert a string to Latin-1 |
| [to_buffer](#to_buffer) | Convert a string to an `ST::buffer<T>` |
| [to_std_string<br />to_std_wstring<br />to_std_u16string<br />to_std_u32string<br />to_std_u8string](#to_std_string) | Get a `std::string` copy of the string data |
| [to_path](#to_path) | Convert a string to a `std::filesystem::path` object |
| [view](#view) | Create a `std::string_view` of all or part of this string |
| [~~operator std::string_view~~](#operator_string_view) | Implicit cast to `std::string_view` of this string |
| [size](#size) | Return the number of UTF-8 bytes contained in the string |
| [empty<br />~~is_empty~~](#empty) | Return whether the string is empty |
| [clear](#clear) | Reset the string to the empty state |
| [to_short<br />to_int<br />to_long<br />to_long_long<br />to_ushort<br />to_uint<br />to_ulong<br />to_ulong_long](#to_int) | Convert a string to an integer |
| [to_float<br />to_double](#to_float) | Convert a string to a floating point number |
| [~~to_int64<br />to_uint64~~](#to_int64) | Convert a string to a 64-bit integer |
| [to_bool](#to_bool) | Convert a string to a boolean |
| [compare<br />compare_i](#compare) | Compare string content lexicographically |
| [compare_n<br />compare_ni](#compare_n) | Compare N characters of string content lexicographically |
| [operator==<br />operator!=<br />operator&lt;](#operator_cmp) | Overloaded operators for string comparison |
| [find](#find) | Find characters or substrings within this string |
| [find_last](#find_last) | Find the last instance of characters or substrings within this string |
| [contains](#contains) | Determine whether a string contains a character or substring |
| [trim_left](#trim_left) | Trim characters from the left side of the string |
| [trim_right](#trim_right) | Trim characters from the right side of the string |
| [trim](#trim) | Trim characters from both sides of the string |
| [substr](#substr) | Extract a substring from part or all of this string |
| [left](#left) | Extract a substring from the left side of this string |
| [right](#right) | Extract a substring from the right side of this string |
| [starts_with](#starts_with) | Determine whether a string starts with a given prefix |
| [ends_with](#ends_with) | Determine whether a string ends with a given suffix |
| [before_first](#before_first) | Extract part of a string before the first match |
| [after_first](#after_first) | Extract part of a string after the first match |
| [before_last](#before_last) | Extract part of a string before the last match |
| [after_last](#after_last) | Extract part of a string after the last match |
| [replace](#replace) | Replace instances of some search text within a string |
| [to_upper](#to_upper) | Convert a string to upper-case |
| [to_lower](#to_lower) | Convert a string to lower-case |
| [split](#split) | Split a string based on a given separator, preserving empty parts |
| [tokenize](#tokenize) | Split a string into tokens separated by one or more delimiters |

## Static Public Members

| Name | Summary |
|------|---------|
| [from_validated](#from_validated) | Convert pre-validated UTF-8 data to an ST::string |
| [from_utf8](#from_utf8) | Convert UTF-8 data to an ST::string |
| [from_utf16](#from_utf16) | Convert UTF-16 data to an ST::string |
| [from_utf32](#from_utf32) | Convert UTF-32 data to an ST::string |
| [from_wchar](#from_wchar) | Convert wchar_t data to an ST::string |
| [from_latin_1](#from_latin_1) | Convert Latin-1 data to an ST::string |
| [from_std_string<br />from_std_wstring](#from_std_string) | Convert `std::string` types to an ST::string |
| [from_path](#from_path) | Convert `std::filesystem::path` objects to an ST::string |
| [from_int<br />from_uint](#from_int) | Create a string representation of an integer |
| [from_float<br />from_double](#from_float) | Create a string representation of floating point numbers |
| [~~from_int64<br />from_uint64~~](#from_int64) | Create a string representation of a 64-bit integer |
| [from_bool](#from_bool) | Create a string representation of a boolean value |
| [fill](#fill) | Create a string whose contents are filled with a given character |

## Related Non-Members

| Name | Summary |
|------|---------|
| [hash](#hash) | Hash functor for use in hashing containers |
| [hash_i](#hash_i) | Case-insensitive hash functor for use in hashing containers |
| [less_i](#less_i) | Case-insensitive less functor for use in sorted containers |
| [equal_i](#equal_i) | Case-insensitive equal functor for use in containers |
| [operator+](#operator_plus) | String concatenation operator |
| [operator==<br />operator!=](#operator_cmp_nm) | String comparison operators |
| [operator"" _st](#operator_st) | ST::string user-defined literal operator |

## Macros

| Name | Summary |
|------|---------|
| [ST_LITERAL](#ST_LITERAL) | Efficient construction of ST::string literals |
| [ST_WHITESPACE](#ST_WHITESPACE) | Default collection of characters to treat as whitespace for `tokenize` |

## Details

`ST::string` provides storage and manipulation tools for Unicode strings.  The
string data is stored internally as UTF-8 (in a [ST::char_buffer](ST%3A%3Abuffer)
object).  This makes it easier for dealing with streams and files already in
UTF-8 encoding, but means that many unicode characters make take up more than
one code point (byte) in the string object.

`ST::string` objects can be easily converted to/from a few other encodings,
including UTF-16, UTF-32 (UCS4), and `wchar_t` arrays (assumed to be either
UTF-16 or UTF-32 depending on the platform).

With the exception of `operator=` and `operator+=` overloads and the [set](#set)()
method, `ST::string` objects are immutable.  All operations which manipulate
the string data (including `operator=` and `operator+=`) will create a new
string buffer internally with a copy of the necessary data.  This means that
all `ST::string` members are re-entrant.  Furthermore, the buffers returned
by [to_utf8](#to_utf8)() and [c_str](#c_str)() are accessors to the string's
internal storage, meaning they do not have to be stored externally in order
to remain valid.

### Faster string Literals

Although it's perfectly valid to create strings with normal C string literals,
`ST::string` provides some helpers which skip the normal validation and checks
when you know the input data is a string literal already encoded as valid
UTF-8 bytes.

~~~c++
// The following are equivalent, but the second line will generally be faster
ST::string greeting = "Hello";
ST::string greeting_2 = ST_LITERAL("Hello");

// If you compiler supports user-defined literals, the second greeting can
// also be written more concisely as
ST::string greeting_3 = "Hello"_st;
~~~

### Dealing with non-unicode data

`ST::string` will by default check that its data is valid UTF-8.  If it finds
any input which it can't encode, it will either report the error or substitute
it with a substitute character (U+FFFD), depending on the conversion options.

It is also possible to tell `ST::string` to skip its checks, if you know the
input data is already valid UTF-8.  However, passing invalid UTF-8 data into
an `ST::string` with [ST::assume_valid](ST%3A%3Autf_conversion#utf_validation_t)
is undefined behavior, and may cause unexpected results and bugs.

Finally, it is possible to treat input as Latin-1 (ISO-8859-1) data, which
always succeeds.  However, passing UTF-8 data as Latin-1 may result in
the individual UTF-8 bytes showing up as Latin-1 character sequences.

~~~c++
char *bad_input = "...";

// This will throw ST::unicode_error with a message about what was wrong if
// the conversion encounters any sequences it can't decode.
ST::string str1(bad_input, ST_AUTO_SIZE, ST::check_validity);

// This will replace any character sequences it can't decode with the Unicode
// substitute character (U+FFFD).
ST::string str3(bad_input, ST_AUTO_SIZE, ST::substitute_invalid);

// This will assume the input is already valid UTF-8.  Passing invalid UTF-8
// data with ST::assume_valid is undefined behavior, and may have unexpected
// results and bugs.
ST::string str4(bad_input, ST_AUTO_SIZE, ST::assume_valid);

// Conversion always succeeds; treat data as Latin-1
ST::string str5 = ST::string::from_latin_1(bad_input);
~~~


## Member Type Documentation

<a name="case_sensitivity_t"></a>
### ST::case_sensitivity_t
~~~c++
enum case_sensitivity_t
{
    case_sensitive,
    case_insensitive
};
~~~

Indicates the case sensitivity for various find and comparison operations.

- **case_sensitive:** Consider upper- and lower-case characters as different
  when doing string comparisons and searches.
- **case_insensitive:** Consider upper- and lower-case characters as equal
  when doing string comparisons and searches.

------


## Member Documentation

<a name="ctor"></a>
### ST::string constructors

| Signature |   |
|-----------|---|
| <tt>string() **noexcept**</tt> | (1) |
| ~~<tt>string(**const** [ST::null_t](ST%3A%3Abuffer#null_t) &amp;) **noexcept**</tt>~~ | (2) |
| <tt>string(**const char** \*cstr, [size_t](http://en.cppreference.com/w/cpp/types/size_t) size = [ST_AUTO_SIZE](ST%3A%3Abuffer#ST_AUTO_SIZE), [utf_validation_t](ST%3A%3Autf_conversion#utf_validation_t) validation = [ST_DEFAULT_VALIDATION](ST%3A%3Autf_conversion#ST_DEFAULT_VALIDATION))</tt> | (3) |
| <tt>string(**const char8_t** \*cstr, [size_t](http://en.cppreference.com/w/cpp/types/size_t) size = [ST_AUTO_SIZE](ST%3A%3Abuffer#ST_AUTO_SIZE), [utf_validation_t](ST%3A%3Autf_conversion#utf_validation_t) validation = [ST_DEFAULT_VALIDATION](ST%3A%3Autf_conversion#ST_DEFAULT_VALIDATION))</tt> | (4) |
| <tt>string(**const wchar_t** \*wstr, [size_t](http://en.cppreference.com/w/cpp/types/size_t) size = [ST_AUTO_SIZE](ST%3A%3Abuffer#ST_AUTO_SIZE), [utf_validation_t](ST%3A%3Autf_conversion#utf_validation_t) validation = [ST_DEFAULT_VALIDATION](ST%3A%3Autf_conversion#ST_DEFAULT_VALIDATION))</tt> | (5) |
| <tt>string(**const char16_t** \*cstr, [size_t](http://en.cppreference.com/w/cpp/types/size_t) size = [ST_AUTO_SIZE](ST%3A%3Abuffer#ST_AUTO_SIZE), [utf_validation_t](ST%3A%3Autf_conversion#utf_validation_t) validation = [ST_DEFAULT_VALIDATION](ST%3A%3Autf_conversion#ST_DEFAULT_VALIDATION))</tt> | (6) |
| <tt>string(**const char32_t** \*cstr, [size_t](http://en.cppreference.com/w/cpp/types/size_t) size = [ST_AUTO_SIZE](ST%3A%3Abuffer#ST_AUTO_SIZE), [utf_validation_t](ST%3A%3Autf_conversion#utf_validation_t) validation = [ST_DEFAULT_VALIDATION](ST%3A%3Autf_conversion#ST_DEFAULT_VALIDATION))</tt> | (7) |
| <tt>string(**const** *string* &amp;copy)</tt> | (8) |
| <tt>string(*string* &amp;&amp;move) **noexcept**</tt> | (9) |
| <tt>string(**const** [ST::char_buffer](ST%3A%3Abuffer) &amp;init, [utf_validation_t](ST%3A%3Autf_conversion#utf_validation_t) validation = [ST_DEFAULT_VALIDATION](ST%3A%3Autf_conversion#ST_DEFAULT_VALIDATION))</tt> | (10) |
| <tt>string([ST::char_buffer](ST%3A%3Abuffer) &amp;&amp;init, [utf_validation_t](ST%3A%3Autf_conversion#utf_validation_t) validation = [ST_DEFAULT_VALIDATION](ST%3A%3Autf_conversion#ST_DEFAULT_VALIDATION))</tt> | (11) |
| <tt>string(**const** [ST::wchar_buffer](ST%3A%3Abuffer) &amp;init, [utf_validation_t](ST%3A%3Autf_conversion#utf_validation_t) validation = [ST_DEFAULT_VALIDATION](ST%3A%3Autf_conversion#ST_DEFAULT_VALIDATION))</tt> | (12) |
| <tt>string(**const** [ST::utf16_buffer](ST%3A%3Abuffer) &amp;init, [utf_validation_t](ST%3A%3Autf_conversion#utf_validation_t) validation = [ST_DEFAULT_VALIDATION](ST%3A%3Autf_conversion#ST_DEFAULT_VALIDATION))</tt> | (13) |
| <tt>string(**const** [ST::utf32_buffer](ST%3A%3Abuffer) &amp;init, [utf_validation_t](ST%3A%3Autf_conversion#utf_validation_t) validation = [ST_DEFAULT_VALIDATION](ST%3A%3Autf_conversion#ST_DEFAULT_VALIDATION))</tt> | (14) |
| <tt>string(**const** [std::string](http://en.cppreference.com/w/cpp/string/basic_string) &amp;init, [utf_validation_t](ST%3A%3Autf_conversion#utf_validation_t) validation = [ST_DEFAULT_VALIDATION](ST%3A%3Autf_conversion#ST_DEFAULT_VALIDATION))</tt> | (15) |
| <tt>string(**const** [std::wstring](http://en.cppreference.com/w/cpp/string/basic_string) &amp;init, [utf_validation_t](ST%3A%3Autf_conversion#utf_validation_t) validation = [ST_DEFAULT_VALIDATION](ST%3A%3Autf_conversion#ST_DEFAULT_VALIDATION))</tt> | (16) |
| <tt>string(**const** [std::u16string](http://en.cppreference.com/w/cpp/string/basic_string) &amp;init, [utf_validation_t](ST%3A%3Autf_conversion#utf_validation_t) validation = [ST_DEFAULT_VALIDATION](ST%3A%3Autf_conversion#ST_DEFAULT_VALIDATION))</tt> | (17) |
| <tt>string(**const** [std::u32string](http://en.cppreference.com/w/cpp/string/basic_string) &amp;init, [utf_validation_t](ST%3A%3Autf_conversion#utf_validation_t) validation = [ST_DEFAULT_VALIDATION](ST%3A%3Autf_conversion#ST_DEFAULT_VALIDATION))</tt> | (18) |
| <tt>string(**const** [std::u8string](http://en.cppreference.com/w/cpp/string/basic_string) &amp;init, [utf_validation_t](ST%3A%3Autf_conversion#utf_validation_t) validation = [ST_DEFAULT_VALIDATION](ST%3A%3Autf_conversion#ST_DEFAULT_VALIDATION))</tt> | (19) |
| <tt>string(**const** [std::string_view](http://en.cppreference.com/w/cpp/string/basic_string_view) &amp;init, [utf_validation_t](ST%3A%3Autf_conversion#utf_validation_t) validation = [ST_DEFAULT_VALIDATION](ST%3A%3Autf_conversion#ST_DEFAULT_VALIDATION))</tt> | (20) |
| <tt>string(**const** [std::wstring_view](http://en.cppreference.com/w/cpp/string/basic_string_view) &amp;init, [utf_validation_t](ST%3A%3Autf_conversion#utf_validation_t) validation = [ST_DEFAULT_VALIDATION](ST%3A%3Autf_conversion#ST_DEFAULT_VALIDATION))</tt> | (21) |
| <tt>string(**const** [std::u16string_view](http://en.cppreference.com/w/cpp/string/basic_string_view) &amp;init, [utf_validation_t](ST%3A%3Autf_conversion#utf_validation_t) validation = [ST_DEFAULT_VALIDATION](ST%3A%3Autf_conversion#ST_DEFAULT_VALIDATION))</tt> | (22) |
| <tt>string(**const** [std::u32string_view](http://en.cppreference.com/w/cpp/string/basic_string_view) &amp;init, [utf_validation_t](ST%3A%3Autf_conversion#utf_validation_t) validation = [ST_DEFAULT_VALIDATION](ST%3A%3Autf_conversion#ST_DEFAULT_VALIDATION))</tt> | (23) |
| <tt>string(**const** [std::u8string_view](http://en.cppreference.com/w/cpp/string/basic_string_view) &amp;init, [utf_validation_t](ST%3A%3Autf_conversion#utf_validation_t) validation = [ST_DEFAULT_VALIDATION](ST%3A%3Autf_conversion#ST_DEFAULT_VALIDATION))</tt> | (24) |
| <tt>string(**const** [std::filesystem::path](http://en.cppreference.com/w/cpp/filesystem/path) &amp;init)</tt> | (25) |

1. Default constructor for strings.  Creates an empty string.
2. Shortcut constructor for empty strings.  This is equivalent to the empty
   constructor (1).
3. Construct a string from the first `size` bytes of the string pointed to by
   `cstr`.  The data is expected to be encoded as UTF-8.
4. Construct a string from the first `size` bytes of the UTF-8 string pointed to
   by `cstr`.
5. Construct a string from the first `size` wide characters of the string pointed
   to by `wstr`.  The data is expected to be encoded as either UTF-16 or
   UTF-32, depending on your platform's wchar_t support.
6. Construct a string from the first `size` characters of the UTF-16 string
   pointed to by `cstr`.
7. Construct a string from the first `size` characters of the UTF-32 string
   pointed to by `cstr`.
8. Construct a string whose contents are a copy of `copy`.
9. Move the contents of `move` into this string object.
10. Construct a string from the contents of `init`.  The data stored in `init` is
   expected to be encoded as UTF-8.
11. Move the contents of `init` into this string's internal UTF-8 buffer. The data
   stored in `init` will still be checked according to `validation`, and is
   expected to be encoded as UTF-8.
12. Construct a string from the wide character data provided in `init`.  The data
   provided in `init` is expected to be encoded as either UTF-16 or UTF-32,
   depending on your platform's wchar_t support.
13. Construct a string from the UTF-16 data provided in `init`.
14. Construct a string from the UTF-32 data provided in `init`.
15. Construct a string from the contents of `init`.  The string data is
   expected to be encoded as UTF-8.
16. Construct a string from the contents of `init`.  The string data
   in `init` is expected to be encoded as either UTF-16 or UTF-32, depending
   on your platform's wchar_t support.
17. Construct a string from the contents of the UTF-16 string in `init`.
18. Construct a string from the contents of the UTF-32 string in `init`.
19. Construct a string from the contents of the UTF-8 string in `init`.
20. Construct a string from the string view captured by `view`.  The string data
   is expected to be encoded as UTF-8.
21. Construct a string from the string view captured by `view`.  The string data
   in `view` is expected to be encoded as either UTF-16 or UTF-32, depending
   on your platform's wchar_t support.
22. Construct a string from the UTF-16 string view captured by `view`.
23. Construct a string from the UTF-32 string view captured by `view`.
24. Construct a string from the UTF-8 string view captured by `view`.
25. Construct a string from the filesystem path in `init`.

For the variants which take a size, if `size` is `ST_AUTO_SIZE`, the length of
the input will be determined as if with `strlen()` or equivalent.  

**Changed in 1.1:** Added `std::string`, `std::wstring`, and `std::filesystem::path`
constructors.

**Changed in 1.7:** Added `const char16_t *`, `const char32_t *`, `std::u16string`,
and `std::u32string` constructors.

**Changed in 2.0:** Added `std::*string_view` constructors.

**Changed in 2.2:** Added `const char8_t *` and `std::u8string*` overloads.

**Changed in 3.4:** Deprecated `null_t` overload.

**See also** [operator=](#operator_eq)(), [set](#set)(), [from_utf8](#from_utf8)(),
[from_utf16](#from_utf16)(), [from_utf32](#from_utf32)(), [from_wchar](#from_wchar)(),
[from_std_string](#from_std_string)(), [from_path](#from_path)()

------

<a name="after_first"></a>
### ST::string::after_first

| Signature |   |
|-----------|---|
| <tt>*string* after_first(**char** sep, [ST::case_sensitivity_t](#case_sensitivity_t) cs = [case_sensitive](#case_sensitivity_t)) **const**</tt> | (1) |
| <tt>*string* after_first(**const char** \*sep, [ST::case_sensitivity_t](#case_sensitivity_t) cs = [case_sensitive](#case_sensitivity_t)) **const**</tt> | (2) |
| <tt>*string* after_first(**const char8_t** \*sep, [ST::case_sensitivity_t](#case_sensitivity_t) cs = [case_sensitive](#case_sensitivity_t)) **const**</tt> | (3) |
| <tt>*string* after_first(**const** *string* &amp;sep, [ST::case_sensitivity_t](#case_sensitivity_t) cs = [case_sensitive](#case_sensitivity_t)) **const**</tt> | (4) |

Returns the part of this string after the first instance of `sep` found
within the string.  If `sep` is not found in the string, an empty string
is returned.

**Changed in 2.2:** Added `const char8_t *` overload.

------

<a name="after_last"></a>
### ST::string::after_last

| Signature |   |
|-----------|---|
| <tt>*string* after_last(**char** sep, [ST::case_sensitivity_t](#case_sensitivity_t) cs = [case_sensitive](#case_sensitivity_t)) **const**</tt> | (1) |
| <tt>*string* after_last(**const char** \*sep, [ST::case_sensitivity_t](#case_sensitivity_t) cs = [case_sensitive](#case_sensitivity_t)) **const**</tt> | (2) |
| <tt>*string* after_last(**const char8_t** \*sep, [ST::case_sensitivity_t](#case_sensitivity_t) cs = [case_sensitive](#case_sensitivity_t)) **const**</tt> | (3) |
| <tt>*string* after_last(**const** *string* &amp;sep, [ST::case_sensitivity_t](#case_sensitivity_t) cs = [case_sensitive](#case_sensitivity_t)) **const**</tt> | (4) |

Returns the part of this string after the last instance of `sep` found
within the string.  If `sep` is not found in the string, the whole string
is returned.

**Changed in 2.2:** Added `const char8_t *` overload.

------

<a name="at"></a>
### ST::string::at

| Signature |
|-----------|
| <tt>**const char** &amp;at([size_t](http://en.cppreference.com/w/cpp/types/size_t) position) **const**</tt> |

Returns a reference to the UTF-8 code unit (byte) at the specified position.
Like [ST::char_buffer::at](ST%3A%3Abuffer#at)(), this is bounds checked and
may throw [std::out_of_range](http://en.cppreference.com/w/cpp/error/out_of_range)
if the provided `position` is outside the string's boundaries.

**Since** string_theory 2.0.

**See also** [c_str](#c_str)(), [operator\[\]](#operator_index)()

------

<a name="back"></a>
### ST::string::back

| Signature |
|-----------|
| <tt>**const char** &amp;back() **const** **noexcept**</tt> |

Return a reference to the last character in the string.  If the string
is empty, this returns a reference to the terminating nul character.

**Since** string_theory 2.0.

------

<a name="before_first"></a>
### ST::string::before_first

| Signature |   |
|-----------|---|
| <tt>*string* before_first(**char** sep, [ST::case_sensitivity_t](#case_sensitivity_t) cs = [case_sensitive](#case_sensitivity_t)) **const**</tt> | (1) |
| <tt>*string* before_first(**const char** \*sep, [ST::case_sensitivity_t](#case_sensitivity_t) cs = [case_sensitive](#case_sensitivity_t)) **const**</tt> | (2) |
| <tt>*string* before_first(**const char8_t** \*sep, [ST::case_sensitivity_t](#case_sensitivity_t) cs = [case_sensitive](#case_sensitivity_t)) **const**</tt> | (3) |
| <tt>*string* before_first(**const** *string* &amp;sep, [ST::case_sensitivity_t](#case_sensitivity_t) cs = [case_sensitive](#case_sensitivity_t)) **const**</tt> | (4) |

Returns the part of this string before the first instance of `sep` found
within the string.  If `sep` is not found in the string, the whole string
is returned.

**Changed in 2.2:** Added `const char8_t *` overload.

------

<a name="before_last"></a>
### ST::string::before_last


| Signature |   |
|-----------|---|
| <tt>*string* before_last(**char** sep, [ST::case_sensitivity_t](#case_sensitivity_t) cs = [case_sensitive](#case_sensitivity_t)) **const**</tt> | (1) |
| <tt>*string* before_last(**const char** \*sep, [ST::case_sensitivity_t](#case_sensitivity_t) cs = [case_sensitive](#case_sensitivity_t)) **const**</tt> | (2) |
| <tt>*string* before_last(**const char8_t** \*sep, [ST::case_sensitivity_t](#case_sensitivity_t) cs = [case_sensitive](#case_sensitivity_t)) **const**</tt> | (3) |
| <tt>*string* before_last(**const** *string* &amp;sep, [ST::case_sensitivity_t](#case_sensitivity_t) cs = [case_sensitive](#case_sensitivity_t)) **const**</tt> | (4) |

Returns the part of this string before the last instance of `sep` found
within the string.  If `sep` is not found in the string, an empty string
is returned.

**Changed in 2.2:** Added `const char8_t *` overload.

------

<a name="begin"></a>
### ST::string::begin

| Signature |   |
|-----------|---|
| <tt>[const_iterator](#public-types) begin() **const** **noexcept**</tt> | (1) |
| <tt>[const_iterator](#public-types) cbegin() **const** **noexcept**</tt> | (2) |

Return an iterator to the beginning of the string.

**Since** string_theory 2.0.

**See also** [end](#end)()

------

<a name="c_str"></a>
### ST::string::c_str

| Signature |   |
|-----------|---|
| <tt>**const char** \*c_str() **const** **noexcept**</tt> | (1) |
| <tt>**const char** \*c_str(**const char** \*substitute) **const** **noexcept**</tt> | (2) |

Returns a pointer to the stored UTF-8 string data.  This buffer should always
be nul-terminated, so it's safe to use in functions which require C-style
string buffers.

For variant #2, If this string is empty, the pointer provided in `substitute`
will be returned instead.

**Changed in 1.7:** Added the variant without a substitute string (#1).  Previously,
the second form would default its parameter to `""`, which was less efficient than
the first variant.

------

<a name="char_at"></a>
### ST::string::char_at [removed]

| Signature |
|-----------|
| <tt>~~**char** char_at([size_t](http://en.cppreference.com/w/cpp/types/size_t) position) **const** **noexcept**~~</tt> |

**Note: This method is deprecated in string_theory 2.0.** New code should
switch to using either [at](#at)() or [operator\[\]](#operator_index)().

Returns the UTF-8 code unit (byte) at the specified position.  Note that this
may return a byte in the middle of a UTF-8 multi-byte sequence!  The
position is not bounds-checked, so accessing positions outside the range
[0, [size](#size)()+1] will result in undefined behavior.

**Deprecated in** string_theory 2.0.

**Removed in** string_theory 3.0.

**See also** [at](#at)(), [operator\[\]](#operator_index)()

------

<a name="clear"></a>
### ST::string::clear

| Signature |
|-----------|
| <tt>**void** clear() **noexcept** |

Clear the string data, resetting this string to the empty state.

**Since** string_theory 3.4

**See also** [empty](#empty)()

------

<a name="compare"></a>
### ST::string::compare

| Signature |   |
|-----------|---|
| <tt>**int** compare(**const** *string* &amp;str, [ST::case_sensitivity_t](#case_sensitivity_t) cs = [case_sensitive](#case_sensitivity_t)) **const** **noexcept**</tt> | (1) |
| <tt>**int** compare(**const char** \*str, [ST::case_sensitivity_t](#case_sensitivity_t) cs = [case_sensitive](#case_sensitivity_t)) **const** **noexcept**</tt> | (2) |
| <tt>**int** compare(**const char8_t** \*str, [ST::case_sensitivity_t](#case_sensitivity_t) cs = [case_sensitive](#case_sensitivity_t)) **const** **noexcept**</tt> | (3) |
| <tt>**int** compare_i(**const** *string* &amp;str) **const** **noexcept**</tt> | (4) |
| <tt>**int** compare_i(**const char** \*str) **const** **noexcept**</tt> | (5) |
| <tt>**int** compare_i(**const char8_t** \*str) **const** **noexcept**</tt> | (6) |

Compare this string to `str` lexicographically, in a manner similar to
`strcmp`.  If this string is "less than" (or "before") `str`, this
function returns a negative value.  If this string is "greater than"
`str`, this function returns a positive value.  If this string and `str`
are considered equal, this returns `0`.

Set `cs` to [case_insensitive](#case_sensitivity_t) in order to perform
a case-insensitive comparison.

The `compare_i()` variants (4-6) are provided as convenience shortcuts for
`compare(str, case_insensitive)`

**Changed in 2.2:** Added the `const char8_t *` overloads.

**See also** [operator==](#operator_cmp)(), [operator&lt;](#operator_cmp)()

------

<a name="compare_n"></a>
### ST::string::compare_n

| Signature |   |
|-----------|---|
| <tt>**int** compare_n(**const** *string* &amp;str, [size_t](http://en.cppreference.com/w/cpp/types/size_t) count, [ST::case_sensitivity_t](#case_sensitivity_t) cs = [case_sensitive](#case_sensitivity_t)) **const** **noexcept**</tt> | (1) |
| <tt>**int** compare_n(**const char** \*str, [size_t](http://en.cppreference.com/w/cpp/types/size_t) count, [ST::case_sensitivity_t](#case_sensitivity_t) cs = [case_sensitive](#case_sensitivity_t)) **const** **noexcept**</tt> | (2) |
| <tt>**int** compare_n(**const char8_t** \*str, [size_t](http://en.cppreference.com/w/cpp/types/size_t) count, [ST::case_sensitivity_t](#case_sensitivity_t) cs = [case_sensitive](#case_sensitivity_t)) **const** **noexcept**</tt> | (3) |
| <tt>**int** compare_ni(**const** *string* &amp;str, [size_t](http://en.cppreference.com/w/cpp/types/size_t) count) **const** **noexcept**</tt> | (4) |
| <tt>**int** compare_ni(**const char** \*str, [size_t](http://en.cppreference.com/w/cpp/types/size_t) count) **const** **noexcept**</tt> | (5) |
| <tt>**int** compare_ni(**const char8_t** \*str, [size_t](http://en.cppreference.com/w/cpp/types/size_t) count) **const** **noexcept**</tt> | (6) |

Compare up to the first `count` bytes of this string to `str`, in a manner
similar to `strncmp`.

Set `cs` to [case_insensitive](#case_sensitivity_t) in order to perform
a case-insensitive comparison.

The `compare_ni()` variants (4-6) are provided as convenience shortcuts for
`compare_n(str, count, case_insensitive)`

**Changed in 2.2:** Added the `const char8_t *` overloads.

**See also** [compare](#compare)()

------

<a name="contains"></a>
### ST::string::contains

| Signature |   |
|-----------|---|
| <tt>**bool** contains(**char** ch, [ST::case_sensitivity_t](#case_sensitivity_t) cs = [case_sensitive](#case_sensitivity_t)) **const** **noexcept**</tt> | (1) |
| <tt>**bool** contains(**const char** \*substr, [ST::case_sensitivity_t](#case_sensitivity_t) cs = [case_sensitive](#case_sensitivity_t)) **const** **noexcept**</tt> | (2) |
| <tt>**bool** contains(**const char8_t** \*substr, [ST::case_sensitivity_t](#case_sensitivity_t) cs = [case_sensitive](#case_sensitivity_t)) **const** **noexcept**</tt> | (3) |
| <tt>**bool** contains(**const** *string* &amp;substr, [ST::case_sensitivity_t](#case_sensitivity_t) cs = [case_sensitive](#case_sensitivity_t)) **const** **noexcept**</tt> | (4) |
| <tt>**bool** contains(**const char** \*substr, [size_t](http://en.cppreference.com/w/cpp/types/size_t) count, [ST::case_sensitivity_t](#case_sensitivity_t) cs = [case_sensitive](#case_sensitivity_t)) **const** **noexcept**</tt> | (5) |
| <tt>**bool** contains(**const char8_t** \*substr, [size_t](http://en.cppreference.com/w/cpp/types/size_t) count, [ST::case_sensitivity_t](#case_sensitivity_t) cs = [case_sensitive](#case_sensitivity_t)) **const** **noexcept**</tt> | (6) |

Returns `true` if `ch` (1) or `substr` (2-4) is contained anywhere in this string.

For variants 5 and 6, no more than `count` bytes are matched from the `substr`.

**Changed in 2.2:** Added `const char8_t *` overload.

**Changed in 3.5:** Added overloads 5-6 with an explicit count.

**See also** [find](#find)()

------

<a name="data"></a>
### ST::string::data

| Signature |   |
|-----------|---|
| <tt>**const char** \*data() **const** **noexcept**</tt> |

Returns a pointer to the stored UTF-8 string data.  This buffer should always
be nul-terminated, so it's safe to use in functions which require C-style
string buffers.

**Since** string_theory 3.5.

------

<a name="empty"></a>
### ST::string::empty

| Signature |   |
|-----------|---|
| <tt>**bool** empty() **const** **noexcept**</tt> | (1) |
| <tt>~~**bool** is_empty() **const** **noexcept**~~</tt> | (2) |

Returns `true` if this string is empty (i.e. its size is `0`).  Note that even
for an empty string, the first character pointed to by [c_str](#c_str)() can
be accessed, and should be the nul character (`'\0'`).

**Changed in 2.0:**  Added `empty()` and deprecated `is_empty()`.

**Changed in 3.0:**  Removed `is_empty()`.

**See also** [size](#size)(), [clear](#clear)()

------

<a name="end"></a>
### ST::string::end

| Signature |   |
|-----------|---|
| <tt>[const_iterator](#public-types) end() **const** **noexcept**</tt> | (1) |
| <tt>[const_iterator](#public-types) cend() **const** **noexcept**</tt> | (2) |

Return an iterator to the end of the string.

**Since** string_theory 2.0.

**See also** [begin](#begin)()

------

<a name="ends_with"></a>
### ST::string::ends_with

| Signature |   |
|-----------|---|
| <tt>**bool** ends_with(**const** *string* &amp;suffix, [ST::case_sensitivity_t](#case_sensitivity_t) cs = [case_sensitive](#case_sensitivity_t)) **const**</tt> | (1) |
| <tt>**bool** ends_with(**const char** \*suffix, [ST::case_sensitivity_t](#case_sensitivity_t) cs = [case_sensitive](#case_sensitivity_t)) **const**</tt> | (2) |
| <tt>**bool** ends_with(**const char8_t** \*suffix, [ST::case_sensitivity_t](#case_sensitivity_t) cs = [case_sensitive](#case_sensitivity_t)) **const**</tt> | (3) |

Return `true` if this string ends with `suffix`.

**Changed in 2.0:** Marked these functions `noexcept`.

**Changed in 2.2:** Added `const char8_t *` overload.

------

<a name="fill"></a>
### ST::string::fill [static]

| Signature |
|-----------|
| <tt>**static** *string* fill([size_t](http://en.cppreference.com/w/cpp/types/size_t) count, **char** c)</tt> |

Create a string which is pre-populated with `count` copies of the ASCII
character in `c`.

------

<a name="find"></a>
### ST::string::find

| Signature |   |
|-----------|---|
| <tt>[ST_ssize_t](ST%3A%3Aconfig#public-types) find(**char** ch, [ST::case_sensitivity_t](#case_sensitivity_t) cs = [case_sensitive](#case_sensitivity_t)) **const** **noexcept**</tt> | (1) |
| <tt>[ST_ssize_t](ST%3A%3Aconfig#public-types) find(**const char** \*substr, [ST::case_sensitivity_t](#case_sensitivity_t) cs = [case_sensitive](#case_sensitivity_t)) **const** **noexcept**</tt> | (2) |
| <tt>[ST_ssize_t](ST%3A%3Aconfig#public-types) find(**const char8_t** \*substr, [ST::case_sensitivity_t](#case_sensitivity_t) cs = [case_sensitive](#case_sensitivity_t)) **const** **noexcept**</tt> | (3) |
| <tt>[ST_ssize_t](ST%3A%3Aconfig#public-types) find(**const** *string* &amp;substr, [ST::case_sensitivity_t](#case_sensitivity_t) cs = [case_sensitive](#case_sensitivity_t)) **const** **noexcept**</tt> | (4) |
| <tt>[ST_ssize_t](ST%3A%3Aconfig#public-types) find([size_t](http://en.cppreference.com/w/cpp/types/size_t) start, **char** ch, [ST::case_sensitivity_t](#case_sensitivity_t) cs = [case_sensitive](#case_sensitivity_t)) **const** **noexcept**</tt> | (5) |
| <tt>[ST_ssize_t](ST%3A%3Aconfig#public-types) find([size_t](http://en.cppreference.com/w/cpp/types/size_t) start, **const char** \*substr, [ST::case_sensitivity_t](#case_sensitivity_t) cs = [case_sensitive](#case_sensitivity_t)) **const** **noexcept**</tt> | (6) |
| <tt>[ST_ssize_t](ST%3A%3Aconfig#public-types) find([size_t](http://en.cppreference.com/w/cpp/types/size_t) start, **const char8_t** \*substr, [ST::case_sensitivity_t](#case_sensitivity_t) cs = [case_sensitive](#case_sensitivity_t)) **const** **noexcept**</tt> | (7) |
| <tt>[ST_ssize_t](ST%3A%3Aconfig#public-types) find([size_t](http://en.cppreference.com/w/cpp/types/size_t) start, **const** *string* &amp;substr, [ST::case_sensitivity_t](#case_sensitivity_t) cs = [case_sensitive](#case_sensitivity_t)) **const** **noexcept**</tt> | (8) |
| <tt>[ST_ssize_t](ST%3A%3Aconfig#public-types) find(**const char** \*substr, [size_t](http://en.cppreference.com/w/cpp/types/size_t) count, [ST::case_sensitivity_t](#case_sensitivity_t) cs = [case_sensitive](#case_sensitivity_t)) **const** **noexcept**</tt> | (9) |
| <tt>[ST_ssize_t](ST%3A%3Aconfig#public-types) find(**const char8_t** \*substr, [size_t](http://en.cppreference.com/w/cpp/types/size_t) count, [ST::case_sensitivity_t](#case_sensitivity_t) cs = [case_sensitive](#case_sensitivity_t)) **const** **noexcept**</tt> | (10) |
| <tt>[ST_ssize_t](ST%3A%3Aconfig#public-types) find([size_t](http://en.cppreference.com/w/cpp/types/size_t) start, **const char** \*substr, [size_t](http://en.cppreference.com/w/cpp/types/size_t) count, [ST::case_sensitivity_t](#case_sensitivity_t) cs = [case_sensitive](#case_sensitivity_t)) **const** **noexcept**</tt> | (11) |
| <tt>[ST_ssize_t](ST%3A%3Aconfig#public-types) find([size_t](http://en.cppreference.com/w/cpp/types/size_t) start, **const char8_t** \*substr, [size_t](http://en.cppreference.com/w/cpp/types/size_t) count, [ST::case_sensitivity_t](#case_sensitivity_t) cs = [case_sensitive](#case_sensitivity_t)) **const** **noexcept**</tt> | (12) |

Find the first instance of `ch` (1, 5) or `substr` (2-4, 6-8) within
the string, and return its byte position.  If `ch` or `substr` isn't
found, returns `-1`.

For variants 5-8, searching starts at byte position `start`.

For variants 9-12, no more than `count` bytes are matched from the `substr`.

**Changed in 1.6:** Added overloads 5, 6 and 8 to start at a specific position.

**Changed in 2.2:** Added `const char8_t *` overloads.

**Changed in 3.5:** Added overloads 9-12 with an explicit count.

------

<a name="find_last"></a>
### ST::string::find_last

| Signature |   |
|-----------|---|
| <tt>[ST_ssize_t](ST%3A%3Aconfig#public-types) find_last(**char** ch, [ST::case_sensitivity_t](#case_sensitivity_t) cs = [case_sensitive](#case_sensitivity_t)) **const** **noexcept**</tt> | (1) |
| <tt>[ST_ssize_t](ST%3A%3Aconfig#public-types) find_last(**const char** \*substr, [ST::case_sensitivity_t](#case_sensitivity_t) cs = [case_sensitive](#case_sensitivity_t)) **const** **noexcept**</tt> | (2) |
| <tt>[ST_ssize_t](ST%3A%3Aconfig#public-types) find_last(**const char8_t** \*substr, [ST::case_sensitivity_t](#case_sensitivity_t) cs = [case_sensitive](#case_sensitivity_t)) **const** **noexcept**</tt> | (3) |
| <tt>[ST_ssize_t](ST%3A%3Aconfig#public-types) find_last(**const** *string* &amp;substr, [ST::case_sensitivity_t](#case_sensitivity_t) cs = [case_sensitive](#case_sensitivity_t)) **const** **noexcept**</tt> | (4) |
| <tt>[ST_ssize_t](ST%3A%3Aconfig#public-types) find_last([size_t](http://en.cppreference.com/w/cpp/types/size_t) max, **char** ch, [ST::case_sensitivity_t](#case_sensitivity_t) cs = [case_sensitive](#case_sensitivity_t)) **const** **noexcept**</tt> | (5) |
| <tt>[ST_ssize_t](ST%3A%3Aconfig#public-types) find_last([size_t](http://en.cppreference.com/w/cpp/types/size_t) max, **const char** \*substr, [ST::case_sensitivity_t](#case_sensitivity_t) cs = [case_sensitive](#case_sensitivity_t)) **const** **noexcept**</tt> | (6) |
| <tt>[ST_ssize_t](ST%3A%3Aconfig#public-types) find_last([size_t](http://en.cppreference.com/w/cpp/types/size_t) max, **const char8_t** \*substr, [ST::case_sensitivity_t](#case_sensitivity_t) cs = [case_sensitive](#case_sensitivity_t)) **const** **noexcept**</tt> | (7) |
| <tt>[ST_ssize_t](ST%3A%3Aconfig#public-types) find_last([size_t](http://en.cppreference.com/w/cpp/types/size_t) max, **const** *string* &amp;substr, [ST::case_sensitivity_t](#case_sensitivity_t) cs = [case_sensitive](#case_sensitivity_t)) **const** **noexcept**</tt> | (8) |
| <tt>[ST_ssize_t](ST%3A%3Aconfig#public-types) find_last(**const char** \*substr, [size_t](http://en.cppreference.com/w/cpp/types/size_t) count, [ST::case_sensitivity_t](#case_sensitivity_t) cs = [case_sensitive](#case_sensitivity_t)) **const** **noexcept**</tt> | (9) |
| <tt>[ST_ssize_t](ST%3A%3Aconfig#public-types) find_last(**const char8_t** \*substr, [size_t](http://en.cppreference.com/w/cpp/types/size_t) count, [ST::case_sensitivity_t](#case_sensitivity_t) cs = [case_sensitive](#case_sensitivity_t)) **const** **noexcept**</tt> | (10) |
| <tt>[ST_ssize_t](ST%3A%3Aconfig#public-types) find_last([size_t](http://en.cppreference.com/w/cpp/types/size_t) max, **const char** \*substr, [size_t](http://en.cppreference.com/w/cpp/types/size_t) count, [ST::case_sensitivity_t](#case_sensitivity_t) cs = [case_sensitive](#case_sensitivity_t)) **const** **noexcept**</tt> | (11) |
| <tt>[ST_ssize_t](ST%3A%3Aconfig#public-types) find_last([size_t](http://en.cppreference.com/w/cpp/types/size_t) max, **const char8_t** \*substr, [size_t](http://en.cppreference.com/w/cpp/types/size_t) count, [ST::case_sensitivity_t](#case_sensitivity_t) cs = [case_sensitive](#case_sensitivity_t)) **const** **noexcept**</tt> | (12) |

Find the last instance of `ch` (1, 5) or `substr` (2-4, 6-8) within
the string, and return its byte position.  If `ch` or `substr` isn't
found, returns `-1`.

For variants 5-8, searching looks only within the first `max` bytes
of the string.

For variants 9-12, no more than `count` bytes are matched from the `substr`.

**Changed in 1.6:** Added overloads 5, 6 and 8 to search within the first `max` bytes.

**Changed in 2.2:** Added `const char8_t *` overloads.

**Changed in 3.5:** Added overloads 9-12 with an explicit count.

------

<a name="from_bool"></a>
### ST::string::from_bool [static]

| Signature |
|-----------|
| <tt>**static** *string* from_bool(**bool** value)</tt> |

Creates the string literal `"true"` or `"false"`, depending on `value`.

------

<a name="from_float"></a>
### ST::string::from_float [static]

| Signature |   |
|-----------|---|
| <tt>**static** *string* from_float(**float** value, **char** format = 'g')</tt> | (1) |
| <tt>**static** *string* from_float(**double** value, **char** format = 'g')</tt> | (2) |
| <tt>**static** *string* from_double(**double** value, **char** format = 'g')</tt> | (3) |

Create a string representation of the floating-point number in `value`.
The format character has the same meaning as printf's floating point formats,
and should be one of `'e'`, `'f'` or `'g'`.

**Changed in 3.2:** Added `from_float(double, char)` overload.

------

<a name="from_int"></a>
### ST::string::from_int [static]

| Signature |   |
|-----------|---|
| <tt>**static** *string* from_int(**short** value, **int** base = 10, **bool** upper_case = **false**)</tt> | (1) |
| <tt>**static** *string* from_int(**int** value, **int** base = 10, **bool** upper_case = **false**)</tt> | (2) |
| <tt>**static** *string* from_int(**long** value, **int** base = 10, **bool** upper_case = **false**)</tt> | (3) |
| <tt>**static** *string* from_int(**long long** value, **int** base = 10, **bool** upper_case = **false**)</tt> | (4) |
| <tt>**static** *string* from_uint(**unsigned short** value, **int** base = 10, **bool** upper_case = **false**)</tt> | (5) |
| <tt>**static** *string* from_uint(**unsigned int** value, **int** base = 10, **bool** upper_case = **false**)</tt> | (6) |
| <tt>**static** *string* from_uint(**unsigned long** value, **int** base = 10, **bool** upper_case = **false**)</tt> | (7) |
| <tt>**static** *string* from_uint(**unsigned long long** value, **int** base = 10, **bool** upper_case = **false**)</tt> | (8) |

Create a string representation of the integer in `value`.

**Changed in 3.2:** Added (`unsigned`) `short`, `long`, `long long` overloads.

------

<a name="from_int64"></a>
### ST::string::from_int64 [static]

| Signature |   |
|-----------|---|
| <tt>~~**static** *string* from_int64(**int64_t** value, **int** base = 10, **bool** upper_case = **false**)~~</tt> | (1) |
| <tt>~~**static** *string* from_uint64(**uint64_t** value, **int** base = 10, **bool** upper_case = **false**)~~</tt> | (2) |

Create a string representation of the 64-bit integer in `value`.

**Deprecated in** string_theory 4.0

------

<a name="from_latin_1"></a>
### ST::string::from_latin_1 [static]

| Signature |   |
|-----------|---|
| <tt>**static** *string* from_latin_1(**const char** \*astr, [size_t](http://en.cppreference.com/w/cpp/types/size_t) size = [ST_AUTO_SIZE](ST%3A%3Abuffer#ST_AUTO_SIZE))</tt> | (1) |
| <tt>**static** *string* from_latin_1(**const** [ST::char_buffer](ST%3A%3Abuffer) &amp;astr)</tt> | (2) |

1. Construct a string from the first `size` bytes of the Latin-1 / ISO-8859-1
   string data in `astr`.  If `size` is `ST_AUTO_SIZE`, the length of the input
   will be determined with `::strlen()`.
2. Construct a string from the Latin-1 / ISO-8859-1 string data in `astr`.

------

<a name="from_std_string"></a>
### ST::string::from_std_string [static]

| Signature |   |
|-----------|---|
| <tt>**static** *string* from_std_string(**const** [std::string](http://en.cppreference.com/w/cpp/string/basic_string) &amp;sstr, [ST::utf_validation_t](ST%3A%3Autf_conversion#utf_validation_t) validation = [ST_DEFAULT_VALIDATION](ST%3A%3Autf_conversion#ST_DEFAULT_VALIDATION))</tt> | (1) |
| <tt>**static** *string* from_std_string(**const** [std::wstring](http://en.cppreference.com/w/cpp/string/basic_string) &amp;wstr, [ST::utf_validation_t](ST%3A%3Autf_conversion#utf_validation_t) validation = [ST_DEFAULT_VALIDATION](ST%3A%3Autf_conversion#ST_DEFAULT_VALIDATION))</tt> | (2) |
| <tt>**static** *string* from_std_wstring(**const** [std::wstring](http://en.cppreference.com/w/cpp/string/basic_string) &amp;wstr, [ST::utf_validation_t](ST%3A%3Autf_conversion#utf_validation_t) validation = [ST_DEFAULT_VALIDATION](ST%3A%3Autf_conversion#ST_DEFAULT_VALIDATION))</tt> | (3) |
| <tt>**static** *string* from_std_string(**const** [std::u16string](http://en.cppreference.com/w/cpp/string/basic_string) &amp;ustr, [ST::utf_validation_t](ST%3A%3Autf_conversion#utf_validation_t) validation = [ST_DEFAULT_VALIDATION](ST%3A%3Autf_conversion#ST_DEFAULT_VALIDATION))</tt> | (4) |
| <tt>**static** *string* from_std_string(**const** [std::u32string](http://en.cppreference.com/w/cpp/string/basic_string) &amp;ustr, [ST::utf_validation_t](ST%3A%3Autf_conversion#utf_validation_t) validation = [ST_DEFAULT_VALIDATION](ST%3A%3Autf_conversion#ST_DEFAULT_VALIDATION))</tt> | (5) |
| <tt>**static** *string* from_std_string(**const** [std::u8string](http://en.cppreference.com/w/cpp/string/basic_string) &amp;ustr, [ST::utf_validation_t](ST%3A%3Autf_conversion#utf_validation_t) validation = [ST_DEFAULT_VALIDATION](ST%3A%3Autf_conversion#ST_DEFAULT_VALIDATION))</tt> | (6) |
| <tt>**static** *string* from_std_string(**const** [std::string_view](http://en.cppreference.com/w/cpp/string/basic_string_view) &amp;view, [ST::utf_validation_t](ST%3A%3Autf_conversion#utf_validation_t) validation = [ST_DEFAULT_VALIDATION](ST%3A%3Autf_conversion#ST_DEFAULT_VALIDATION))</tt> | (7) |
| <tt>**static** *string* from_std_string(**const** [std::wstring_view](http://en.cppreference.com/w/cpp/string/basic_string_view) &amp;view, [ST::utf_validation_t](ST%3A%3Autf_conversion#utf_validation_t) validation = [ST_DEFAULT_VALIDATION](ST%3A%3Autf_conversion#ST_DEFAULT_VALIDATION))</tt> | (8) |
| <tt>**static** *string* from_std_wstring(**const** [std::wstring_view](http://en.cppreference.com/w/cpp/string/basic_string_view) &amp;view, [ST::utf_validation_t](ST%3A%3Autf_conversion#utf_validation_t) validation = [ST_DEFAULT_VALIDATION](ST%3A%3Autf_conversion#ST_DEFAULT_VALIDATION))</tt> | (9) |
| <tt>**static** *string* from_std_string(**const** [std::u16string_view](http://en.cppreference.com/w/cpp/string/basic_string_view) &amp;view, [ST::utf_validation_t](ST%3A%3Autf_conversion#utf_validation_t) validation = [ST_DEFAULT_VALIDATION](ST%3A%3Autf_conversion#ST_DEFAULT_VALIDATION))</tt> | (10) |
| <tt>**static** *string* from_std_string(**const** [std::u32string_view](http://en.cppreference.com/w/cpp/string/basic_string_view) &amp;view, [ST::utf_validation_t](ST%3A%3Autf_conversion#utf_validation_t) validation = [ST_DEFAULT_VALIDATION](ST%3A%3Autf_conversion#ST_DEFAULT_VALIDATION))</tt> | (11) |
| <tt>**static** *string* from_std_string(**const** [std::u8string_view](http://en.cppreference.com/w/cpp/string/basic_string_view) &amp;view, [ST::utf_validation_t](ST%3A%3Autf_conversion#utf_validation_t) validation = [ST_DEFAULT_VALIDATION](ST%3A%3Autf_conversion#ST_DEFAULT_VALIDATION))</tt> | (12) |

Construct a string from a `std::string` or `std::string_view`.  The string
is expected to be encoded as the appropriate UTF encoding for the string type
(see [set](#set)() for details).

**Since** string_theory 1.1.

**Changed in 1.7:** Added `std::u16string` and `std::u32string` overloads.

**Changed in 2.0:** Added `std::*string_view` overloads.

**Changed in 2.2:** Added `std::u8string*` overloads.

**See also** [*(constructor)*](#ctor), [set](#set)()

------

<a name="from_path"></a>
### ST::string::from_path [static]

| Signature |
|-----------|
| <tt>**static** *string* from_path(**const** [std::filesystem::path](http://en.cppreference.com/w/cpp/filesystem/path) &amp;path)</tt> |

Construct a string from a filesystem path, using the system's default encoding.

**Since** string_theory 1.1.

------

<a name="from_utf8"></a>
### ST::string::from_utf8 [static]

| Signature |   |
|-----------|---|
| <tt>**static** *string* from_utf8(**const char** \*utf8, [size_t](http://en.cppreference.com/w/cpp/types/size_t) size = [ST_AUTO_SIZE](ST%3A%3Abuffer#ST_AUTO_SIZE), [ST::utf_validation_t](ST%3A%3Autf_conversion#utf_validation_t) validation = [ST_DEFAULT_VALIDATION](ST%3A%3Autf_conversion#ST_DEFAULT_VALIDATION))</tt> | (1) |
| <tt>**static** *string* from_utf8(**const char8_t** \*utf8, [size_t](http://en.cppreference.com/w/cpp/types/size_t) size = [ST_AUTO_SIZE](ST%3A%3Abuffer#ST_AUTO_SIZE), [ST::utf_validation_t](ST%3A%3Autf_conversion#utf_validation_t) validation = [ST_DEFAULT_VALIDATION](ST%3A%3Autf_conversion#ST_DEFAULT_VALIDATION))</tt> | (2) |
| <tt>**static** *string* from_utf8(**const** [ST::char_buffer](ST%3A%3Abuffer) &amp;utf8, [ST::utf_validation_t](ST%3A%3Autf_conversion#utf_validation_t) validation = [ST_DEFAULT_VALIDATION](ST%3A%3Autf_conversion#ST_DEFAULT_VALIDATION))</tt> | (3) |

1. Construct a string from the first `size` bytes of the UTF-8 string data in
   `utf8`.  If `size` is `ST_AUTO_SIZE`, the length of the input will be
   determined as if with `strlen()`.
2. Construct a string from the first `size` bytes of the UTF-8 string data in
   `utf8`.  If `size` is `ST_AUTO_SIZE`, the length of the input will be
   determined as if with `strlen()`.
3. Construct a string from the UTF-8 string data in `utf8`.

**Changed in 2.2:** Added `const char8_t *` overload.

------

<a name="from_utf16"></a>
### ST::string::from_utf16 [static]

| Signature |   |
|-----------|---|
| <tt>**static** *string* from_utf16(**const char16_t** \*utf16, [size_t](http://en.cppreference.com/w/cpp/types/size_t) size = [ST_AUTO_SIZE](ST%3A%3Abuffer#ST_AUTO_SIZE), [ST::utf_validation_t](ST%3A%3Autf_conversion#utf_validation_t) validation = [ST_DEFAULT_VALIDATION](ST%3A%3Autf_conversion#ST_DEFAULT_VALIDATION))</tt> | (1) |
| <tt>**static** *string* from_utf16(**const** [ST::utf16_buffer](ST%3A%3Abuffer) &amp;utf16, [ST::utf_validation_t](ST%3A%3Autf_conversion#utf_validation_t) validation = [ST_DEFAULT_VALIDATION](ST%3A%3Autf_conversion#ST_DEFAULT_VALIDATION))</tt> | (2) |

1. Construct a string from the first `size` characters of the UTF-16 string data
   in `utf16`.  If `size` is `ST_AUTO_SIZE`, the length of the input will be
   determined with the equivalent of `strlen()`.
2. Construct a string from the UTF-16 string data in `utf16`.

------

<a name="from_utf32"></a>
### ST::string::from_utf32 [static]

| Signature |   |
|-----------|---|
| <tt>**static** *string* from_utf32(**const char32_t** \*utf32, [size_t](http://en.cppreference.com/w/cpp/types/size_t) size = [ST_AUTO_SIZE](ST%3A%3Abuffer#ST_AUTO_SIZE), [ST::utf_validation_t](ST%3A%3Autf_conversion#utf_validation_t) validation = [ST_DEFAULT_VALIDATION](ST%3A%3Autf_conversion#ST_DEFAULT_VALIDATION))</tt> | (1) |
| <tt>**static** *string* from_utf32(**const** [ST::utf32_buffer](ST%3A%3Abuffer) &amp;utf32, [ST::utf_validation_t](ST%3A%3Autf_conversion#utf_validation_t) validation = [ST_DEFAULT_VALIDATION](ST%3A%3Autf_conversion#ST_DEFAULT_VALIDATION))</tt> | (2) |

1. Construct a string from the first `size` characters of the UTF-32 string data
   in `utf32`.  If `size` is `ST_AUTO_SIZE`, the length of the input will be
   determined with the equivalent of `strlen()`.
2. Construct a string from the UTF-32 string data in `utf32`.

------

<a name="from_validated"></a>
### ST::string::from_validated

| Signature |   |
|-----------|---|
| <tt>**static** *string* from_validated(**const char** \*text, [size_t](http://en.cppreference.com/w/cpp/types/size_t) size)</tt> | (1) |
| <tt>**static** *string* from_validated(**const char8_t** \*text, [size_t](http://en.cppreference.com/w/cpp/types/size_t) size)</tt> | (2) |
| <tt>**static** *string* from_validated(**const** [ST::char_buffer](ST%3A%3Abuffer) &amp;buffer)</tt> | (3) |
| <tt>**static** *string* from_validated([ST::char_buffer](ST%3A%3Abuffer) &amp;&amp;buffer)</tt> | (4) |

1. Construct a string from the validated UTF-8 data pointed to by `text`.
2. Construct a string from the validated UTF-8 data pointed to by `text`.
3. Construct a string from the validated UTF-8 buffer in `buffer`.
4. Construct a string owning the validated UTF-8 buffer in `buffer`.

**Since** string_theory 2.2.

**See also** [set_validated](#set_validated)()

------

<a name="from_wchar"></a>
### ST::string::from_wchar [static]

| Signature |   |
|-----------|---|
| <tt>**static** *string* from_wchar(**const wchar_t** \*wstr, [size_t](http://en.cppreference.com/w/cpp/types/size_t) size = [ST_AUTO_SIZE](ST%3A%3Abuffer#ST_AUTO_SIZE), [ST::utf_validation_t](ST%3A%3Autf_conversion#utf_validation_t) validation = [ST_DEFAULT_VALIDATION](ST%3A%3Autf_conversion#ST_DEFAULT_VALIDATION))</tt> | (1) |
| <tt>**static** *string* from_wchar(**const** [ST::wchar_buffer](ST%3A%3Abuffer) &amp;wstr, [ST::utf_validation_t](ST%3A%3Autf_conversion#utf_validation_t) validation = [ST_DEFAULT_VALIDATION](ST%3A%3Autf_conversion#ST_DEFAULT_VALIDATION))</tt> | (2) |

1. Construct a string from the first `size` wide characters of the wide string
   data in `wstr`.  If `size` is `ST_AUTO_SIZE`, the length of the input will be
   determined with `wcslen()`.
2. Construct a string from the wide character string data in `wstr`.

Note that the data is expected to be either UTF-16 or UTF-32 encoded,
depending on your platform's wchar_t support.

------

<a name="front"></a>
### ST::string::front

| Signature |
|-----------|
| <tt>**const char** &amp;front() **const** **noexcept**</tt> |

Return a reference to the first character in the string.  If the string
is empty, this returns a reference to the terminating nul character.

**Since** string_theory 2.0.

------

<a name="left"></a>
### ST::string::left

| Signature |
|-----------|
| <tt>*string* left([size_t](http://en.cppreference.com/w/cpp/types/size_t) size) **const** |

Convenience function to extract a substring from the left side of the string.
This is equivalent to [substr](#substr)(0, size).

**See also** [substr](#substr)()

------

<a name="operator_eq"></a>
### ST::string::operator=

| Signature |   |
|-----------|---|
| ~~<tt>*string* &amp;**operator**=(**const** [ST::null_t](ST%3A%3Abuffer#null_t) &amp;) **noexcept**</tt>~~ | (1) |
| <tt>*string* &amp;**operator**=(**const char** \*cstr)</tt> | (2) |
| <tt>*string* &amp;**operator**=(**const char8_t** \*cstr)</tt> | (3) |
| <tt>*string* &amp;**operator**=(**const wchar_t** \*wstr)</tt> | (4) |
| <tt>*string* &amp;**operator**=(**const char16_t** \*cstr)</tt> | (5) |
| <tt>*string* &amp;**operator**=(**const char32_t** \*cstr)</tt> | (6) |
| <tt>*string* &amp;**operator**=(**const** *string* &amp;copy)</tt> | (7) |
| <tt>*string* &amp;**operator**=(*string* &amp;&amp;move) **noexcept**</tt> | (8) |
| <tt>*string* &amp;**operator**=(**const** [ST::char_buffer](ST%3A%3Abuffer) &amp;init)</tt> | (9) |
| <tt>*string* &amp;**operator**=([ST::char_buffer](ST%3A%3Abuffer) &amp;&amp;init)</tt> | (10) |
| <tt>*string* &amp;**operator**=(**const** [ST::wchar_buffer](ST%3A%3Abuffer) &amp;init)</tt> | (11) |
| <tt>*string* &amp;**operator**=(**const** [ST::utf16_buffer](ST%3A%3Abuffer) &amp;init)</tt> | (12) |
| <tt>*string* &amp;**operator**=(**const** [ST::utf32_buffer](ST%3A%3Abuffer) &amp;init)</tt> | (13) |
| <tt>*string* &amp;**operator**=(**const** [std::string](http://en.cppreference.com/w/cpp/string/basic_string) &amp;init)</tt> | (14) |
| <tt>*string* &amp;**operator**=(**const** [std::wstring](http://en.cppreference.com/w/cpp/string/basic_string) &amp;init)</tt> | (15) |
| <tt>*string* &amp;**operator**=(**const** [std::u16string](http://en.cppreference.com/w/cpp/string/basic_string) &amp;init)</tt> | (16) |
| <tt>*string* &amp;**operator**=(**const** [std::u32string](http://en.cppreference.com/w/cpp/string/basic_string) &amp;init)</tt> | (17) |
| <tt>*string* &amp;**operator**=(**const** [std::u8string](http://en.cppreference.com/w/cpp/string/basic_string) &amp;init)</tt> | (18) |
| <tt>*string* &amp;**operator**=(**const** [std::string_view](http://en.cppreference.com/w/cpp/string/basic_string_view) &amp;init)</tt> | (19) |
| <tt>*string* &amp;**operator**=(**const** [std::wstring_view](http://en.cppreference.com/w/cpp/string/basic_string_view) &amp;init)</tt> | (20) |
| <tt>*string* &amp;**operator**=(**const** [std::u16string_view](http://en.cppreference.com/w/cpp/string/basic_string_view) &amp;init)</tt> | (21) |
| <tt>*string* &amp;**operator**=(**const** [std::u32string_view](http://en.cppreference.com/w/cpp/string/basic_string_view) &amp;init)</tt> | (22) |
| <tt>*string* &amp;**operator**=(**const** [std::u8string_view](http://en.cppreference.com/w/cpp/string/basic_string_view) &amp;init)</tt> | (23) |
| <tt>*string* &amp;**operator**=(**const** [std::filesystem::path](http://en.cppreference.com/w/cpp/filesystem/path) &amp;init)</tt> | (24) |

1. Shortcut operator=() overload to reset the string to the empty string.
   Equivalent to calling [clear](#clear)().
2. Set the string content to the contents of the string pointed to by `cstr`.
   This is equivalent to [set](#set)(cstr).
3. Set the string content to the contents of the string pointed to by `cstr`.
   This is equivalent to [set](#set)(cstr).
4. Set the string content from the wide string pointed to by `wstr`.  This is
   equivalent to [set](#set)(wstr).
5. Set the string content from the UTF-16 string pointed to by `cstr`.  This is
   equivalent to [set](#set)(cstr).
6. Set the string content from the UTF-32 string pointed to by `cstr`.  This is
   equivalent to [set](#set)(cstr).
7. Set the string to the same value as `copy`.
8. Move the contents of `move` into this string object.
9. Set the string from the contents of `init`.  The data stored in `init` is
   expected to be encoded as UTF-8.
10. Move the contents of `init` into this string's internal UTF-8 buffer. The data
   stored in `init` will still be checked according to `validation`, and is
   expected to be encoded as UTF-8.
11. Set the string content from the wide character data provided in `init`.
   The data provided in `init` is expected to be encoded as either UTF-16 or
   UTF-32, depending on your platform's wchar_t support.
12. Set the string content from the UTF-16 data provided in `init`.
13. Set the string content from the UTF-32 data provided in `init`.
14. Set the string content from the string in `init`.  The string data is
   expected to be encoded as UTF-8.
15. Set the string content from the wide string in `init`. The string data is
   expected to be encoded as either UTF-16 or UTF-32, depending on your
   platform's wchar_t support.
16. Set the string content from the UTF-16 string in `init`.
17. Set the string content from the UTF-32 string in `init`.
18. Set the string content from the UTF-8 string in `init`.
19. Set the string content from the string view contained in `view`.  The string
   data is expected to be encoded as UTF-8.
20. Set the string content from the wide string view contained in `init`. The
   string data is expected to be encoded as either UTF-16 or UTF-32, depending
   on your platform's wchar_t support.
21. Set the string content from the UTF-16 string view contained in `init`.
22. Set the string content from the UTF-32 string view contained in `init`.
23. Set the string content from the UTF-8 string view contained in `init`.
24. Set the string content from the filesystem path in `init`.

**Changed in 1.1:** Added `std::string`, `std::wstring`, and `std::filesystem::path`
overloads.

**Changed in 1.7:** Added `const char16_t *`, `const char32_t *`, `std::u16string`,
and `std::u32string` overloads.

**Changed in 2.0:** Added `std::*string_view` overloads.

**Changed in 2.2:** Added `const char8_t *` and `std::u8string*` overloads.

**Changed in 3.4:** Deprecated `null_t` overload.

**See also** [*(constructor)*](#ctor), [set](#set)()

------

<a name="operator_pluseq"></a>
### ST::string::operator+=

| Signature |   |
|-----------|---|
| <tt>*string* &amp;**operator**+=(**const char** \*cstr)</tt> | (1) |
| <tt>*string* &amp;**operator**+=(**const wchar_t** \*wstr)</tt> | (2) |
| <tt>*string* &amp;**operator**+=(**const char16_t** \*cstr)</tt> | (3) |
| <tt>*string* &amp;**operator**+=(**const char32_t** \*cstr)</tt> | (4) |
| <tt>*string* &amp;**operator**+=(**const char8_t** \*cstr)</tt> | (5) |
| <tt>*string* &amp;**operator**+=(**const** *string* &amp;other)</tt> | (6) |
| <tt>*string* &amp;**operator**+=(**char** ch)</tt> | (7) |
| <tt>*string* &amp;**operator**+=(**wchar_t** ch)</tt> | (8) |
| <tt>*string* &amp;**operator**+=(**char16_t** ch)</tt> | (9) |
| <tt>*string* &amp;**operator**+=(**char32_t** ch)</tt> | (10) |

1. Append the contents of `cstr` to the end of this string.  The input is
   expected to be encoded as UTF-8.
2. Append the contents of `wstr` to the end of this string.  The input is
   converted to UTF-8 in the same manner as [from_wchar](#from_wchar)().
3. Append the contents of `cstr` to the end of this string.  The input is
   converted to UTF-8 in the same manner as [from_utf16](#from_utf16)().
4. Append the contents of `cstr` to the end of this string.  The input is
   converted to UTF-8 in the same manner as [from_utf32](#from_utf32)().
5. Append the contents of `cstr` to the end of this string.
6. Append the contents of `other` to the end of this string.
7. Append the ASCII character `ch` to the end of this string.
8. Append the wide character `ch` to the end of this string.
9. Append the unicode character `ch` to the end of this string.
10. Append the unicode character `ch` to the end of this string.

**Changed in 1.6:** Added overloads 6-9 to append individual characters.

**Changed in 1.7:** Added `const char16_t *` and `const char32_t *` overloads.

**Changed in 2.2:** Added `const char8_t *` and `std::u8string*` overloads.

------

<a name="operator_cmp"></a>
### ST::string comparison operators

| Signature |   |
|-----------|---|
| ~~<tt>**bool** **operator**==(**const** [ST::null_t](ST%3A%3Abuffer#null_t) &amp;) **const** **noexcept**</tt>~~ | (1) |
| <tt>**bool** **operator**==(**const** *string* &amp;other) **const** **noexcept**</tt> | (2) |
| <tt>**bool** **operator**==(**const char** \*other) **const** **noexcept**</tt> | (3) |
| <tt>**bool** **operator**==(**const char8_t** \*other) **const** **noexcept**</tt> | (4) |
| ~~<tt>**bool** **operator**!=(**const** [ST::null_t](ST%3A%3Abuffer#null_t) &amp;) **const** **noexcept**</tt>~~ | (5) |
| <tt>**bool** **operator**!=(**const** *string* &amp;other) **const** **noexcept**</tt> | (6) |
| <tt>**bool** **operator**!=(**const char** \*other) **const** **noexcept**</tt> | (7) |
| <tt>**bool** **operator**!=(**const char8_t** \*other) **const** **noexcept**</tt> | (8) |
| <tt>**bool** **operator**&lt;(**const** *string* &amp;other) **const** **noexcept**</tt> | (9) |

1. Returns [empty](#empty)().
2. Convenience operator.  This is equivalent to checking
   [compare](#compare)(other, ST::case_sensitive) == `0`
3. Convenience operator.  This is equivalent to checking
   [compare](#compare)(other, ST::case_sensitive) == `0`
4. Convenience operator.  This is equivalent to checking
   [compare](#compare)(other, ST::case_sensitive) == `0`
5. Returns \![empty](#empty)().
6. Convenience operator.  This is equivalent to checking
   [compare](#compare)(other, ST::case_sensitive) != `0`
7. Convenience operator.  This is equivalent to checking
   [compare](#compare)(other, ST::case_sensitive) != `0`
8. Convenience operator.  This is equivalent to checking
   [compare](#compare)(other, ST::case_sensitive) != `0`
9. Convenience operator.  This is provided to work with `std::less` for
   STL-style containers.

For more control over string comparisons, see the [compare](#compare)()
family of functions.

**Changed in 2.2:** Added `const char8_t *` overloads.

**Changed in 3.4:** Deprecated `null_t` overloads.

**See also** [compare](#compare)(), struct [less_i](#less_i)

------

<a name="operator_index"></a>
### ST::string::operator\[\]

| Signature |
|-----------|
| <tt>**const char** &amp;**operator**\[\]([size_t](http://en.cppreference.com/w/cpp/types/size_t) position) **const** **noexcept**</tt> |

Returns a reference to the UTF-8 code unit (byte) at the specified position.
Like [ST::char_buffer::operator\[\]](ST%3A%3Abuffer#operator_index)(), this is not
bounds checked.  However, accessing characters outside of the string and its
terminating nul character will result in undefined behavior.

**Since** string_theory 2.0.

**See also** [c_str](#c_str)(), [at](#at)()

------

<a name="operator_string_view"></a>
### ST::string::operator std::string_view [removed]

| Signature |
|-----------|
| ~~<tt>**operator** [std::string_view](http://en.cppreference.com/w/cpp/string/basic_string_view)() **const**</tt>~~ |

This operator overload allows implicit conversion of an `ST::string` to a
[std::string_view](http://en.cppreference.com/w/cpp/string/basic_string_view)
into the entire contents of the string.

**Since** string_theory 2.0.

**Removed in** string_theory 3.0.

------

<a name="rbegin"></a>
### ST::string::rbegin

| Signature |   |
|-----------|---|
| <tt>[const_reverse_iterator](#public-types) rbegin() **const** **noexcept**</tt> | (1) |
| <tt>[const_reverse_iterator](#public-types) crbegin() **const** **noexcept**</tt> | (2) |

Return a reverse iterator to the reverse-start of the string.

**Since** string_theory 2.0.

**See also** [rend](#rend)()

------

<a name="rend"></a>
### ST::string::rend

| Signature |   |
|-----------|---|
| <tt>[const_reverse_iterator](#public-types) rend() **const** **noexcept**</tt> | (1) |
| <tt>[const_reverse_iterator](#public-types) crend() **const** **noexcept**</tt> | (2) |

Return a reverse iterator to the reverse-end of the buffer.

**Since** string_theory 2.0.

**See also** [rbegin](#rbegin)()

------

<a name="replace"></a>
### ST::string::replace

| Signature |   |
|-----------|---|
| <tt>*string* replace(**const char** \*from, **const char** \*to, [ST::case_sensitivity_t](#case_sensitivity_t) cs = [case_sensitive](#case_sensitivity_t), [ST::utf_validation_t](ST%3A%3Autf_conversion#utf_validation_t) validation = [ST_DEFAULT_VALIDATION](ST%3A%3Autf_conversion#ST_DEFAULT_VALIDATION)) **const**</tt> | (1) |
| <tt>*string* replace(**const** *string* &amp;from, **const char** \*to, [ST::case_sensitivity_t](#case_sensitivity_t) cs = [case_sensitive](#case_sensitivity_t), [ST::utf_validation_t](ST%3A%3Autf_conversion#utf_validation_t) validation = [ST_DEFAULT_VALIDATION](ST%3A%3Autf_conversion#ST_DEFAULT_VALIDATION)) **const**</tt> | (2) |
| <tt>*string* replace(**const char** \*from, **const** *string* &amp;to, [ST::case_sensitivity_t](#case_sensitivity_t) cs = [case_sensitive](#case_sensitivity_t), [ST::utf_validation_t](ST%3A%3Autf_conversion#utf_validation_t) validation = [ST_DEFAULT_VALIDATION](ST%3A%3Autf_conversion#ST_DEFAULT_VALIDATION)) **const**</tt> | (3) |
| ~~<tt>*string* replace(**const** *string* &amp;from, **const** *string* &amp;to, [ST::case_sensitivity_t](#case_sensitivity_t) cs = [case_sensitive](#case_sensitivity_t), [ST::utf_validation_t](ST%3A%3Autf_conversion#utf_validation_t) validation = [ST_DEFAULT_VALIDATION](ST%3A%3Autf_conversion#ST_DEFAULT_VALIDATION)) **const**</tt>~~ | (4) |
| <tt>*string* replace(**const** *string* &amp;from, **const** *string* &amp;to, [ST::case_sensitivity_t](#case_sensitivity_t) cs = [case_sensitive](#case_sensitivity_t)) **const**</tt> | (5) |
| <tt>*string* replace(**const char8_t** \*from, **const char8_t** \*to, [ST::case_sensitivity_t](#case_sensitivity_t) cs = [case_sensitive](#case_sensitivity_t), [ST::utf_validation_t](ST%3A%3Autf_conversion#utf_validation_t) validation = [ST_DEFAULT_VALIDATION](ST%3A%3Autf_conversion#ST_DEFAULT_VALIDATION)) **const**</tt> | (6) |
| <tt>*string* replace(**const** *string* &amp;from, **const char8_t** \*to, [ST::case_sensitivity_t](#case_sensitivity_t) cs = [case_sensitive](#case_sensitivity_t), [ST::utf_validation_t](ST%3A%3Autf_conversion#utf_validation_t) validation = [ST_DEFAULT_VALIDATION](ST%3A%3Autf_conversion#ST_DEFAULT_VALIDATION)) **const**</tt> | (7) |
| <tt>*string* replace(**const char8_t** \*from, **const** *string* &amp;to, [ST::case_sensitivity_t](#case_sensitivity_t) cs = [case_sensitive](#case_sensitivity_t), [ST::utf_validation_t](ST%3A%3Autf_conversion#utf_validation_t) validation = [ST_DEFAULT_VALIDATION](ST%3A%3Autf_conversion#ST_DEFAULT_VALIDATION)) **const**</tt> | (8) |

Return a string which has all instances of the string `from` replaced with
the string in `to`.

**Changed in 2.2:** Added `const char8_t *` overloads.

**Changed in 3.0:** Added overload #5 and deprecated #4.

------

<a name="right"></a>
### ST::string::right

| Signature |
|-----------|
| <tt>*string* right([size_t](http://en.cppreference.com/w/cpp/types/size_t) size) **const**</tt> |

Convenience function to extract a substring from the right side of the string.
This is equivalent to [substr](#substr)(-size).

**See also** [substr](#substr)()

------

<a name="set"></a>
### ST::string::set

| Signature |   |
|-----------|---|
| ~~<tt>**void** set(**const** [ST::null_t](ST%3A%3Abuffer#null_t) &amp;) **noexcept**</tt>~~ | (1) |
| <tt>**void** set(**const char** \*cstr, [size_t](http://en.cppreference.com/w/cpp/types/size_t) size = [ST_AUTO_SIZE](ST%3A%3Abuffer#ST_AUTO_SIZE), [ST::utf_validation_t](ST%3A%3Autf_conversion#utf_validation_t) validation = [ST_DEFAULT_VALIDATION](ST%3A%3Autf_conversion#ST_DEFAULT_VALIDATION))</tt> | (2) |
| <tt>**void** set(**const wchar_t** \*wstr, [size_t](http://en.cppreference.com/w/cpp/types/size_t) size = [ST_AUTO_SIZE](ST%3A%3Abuffer#ST_AUTO_SIZE), [ST::utf_validation_t](ST%3A%3Autf_conversion#utf_validation_t) validation = [ST_DEFAULT_VALIDATION](ST%3A%3Autf_conversion#ST_DEFAULT_VALIDATION))</tt> | (3) |
| <tt>**void** set(**const char16_t** \*cstr, [size_t](http://en.cppreference.com/w/cpp/types/size_t) size = [ST_AUTO_SIZE](ST%3A%3Abuffer#ST_AUTO_SIZE), [ST::utf_validation_t](ST%3A%3Autf_conversion#utf_validation_t) validation = [ST_DEFAULT_VALIDATION](ST%3A%3Autf_conversion#ST_DEFAULT_VALIDATION))</tt> | (4) |
| <tt>**void** set(**const char32_t** \*cstr, [size_t](http://en.cppreference.com/w/cpp/types/size_t) size = [ST_AUTO_SIZE](ST%3A%3Abuffer#ST_AUTO_SIZE), [ST::utf_validation_t](ST%3A%3Autf_conversion#utf_validation_t) validation = [ST_DEFAULT_VALIDATION](ST%3A%3Autf_conversion#ST_DEFAULT_VALIDATION))</tt> | (5) |
| <tt>**void** set(**const char8_t** \*cstr, [size_t](http://en.cppreference.com/w/cpp/types/size_t) size = [ST_AUTO_SIZE](ST%3A%3Abuffer#ST_AUTO_SIZE), [ST::utf_validation_t](ST%3A%3Autf_conversion#utf_validation_t) validation = [ST_DEFAULT_VALIDATION](ST%3A%3Autf_conversion#ST_DEFAULT_VALIDATION))</tt> | (6) |
| <tt>**void** set(**const** *string* &amp;copy)</tt> | (7) |
| <tt>**void** set(*string* &amp;&amp;move) **noexcept**</tt> | (8) |
| <tt>**void** set(**const** [ST::char_buffer](ST%3A%3Abuffer) &amp;init, [ST::utf_validation_t](ST%3A%3Autf_conversion#utf_validation_t) validation = [ST_DEFAULT_VALIDATION](ST%3A%3Autf_conversion#ST_DEFAULT_VALIDATION))</tt> | (9) |
| <tt>**void** set([ST::char_buffer](ST%3A%3Abuffer) &amp;&amp;init, [ST::utf_validation_t](ST%3A%3Autf_conversion#utf_validation_t) validation = [ST_DEFAULT_VALIDATION](ST%3A%3Autf_conversion#ST_DEFAULT_VALIDATION))</tt> | (10) |
| <tt>**void** set(**const** [ST::wchar_buffer](ST%3A%3Abuffer) &amp;init, [ST::utf_validation_t](ST%3A%3Autf_conversion#utf_validation_t) validation = [ST_DEFAULT_VALIDATION](ST%3A%3Autf_conversion#ST_DEFAULT_VALIDATION))</tt> | (11) |
| <tt>**void** set(**const** [ST::utf16_buffer](ST%3A%3Abuffer) &amp;init, [ST::utf_validation_t](ST%3A%3Autf_conversion#utf_validation_t) validation = [ST_DEFAULT_VALIDATION](ST%3A%3Autf_conversion#ST_DEFAULT_VALIDATION))</tt> | (12) |
| <tt>**void** set(**const** [ST::utf32_buffer](ST%3A%3Abuffer) &amp;init, [ST::utf_validation_t](ST%3A%3Autf_conversion#utf_validation_t) validation = [ST_DEFAULT_VALIDATION](ST%3A%3Autf_conversion#ST_DEFAULT_VALIDATION))</tt> | (13) |
| <tt>**void** set(**const** [std::string](http://en.cppreference.com/w/cpp/string/basic_string) &amp;init, [ST::utf_validation_t](ST%3A%3Autf_conversion#utf_validation_t) validation = [ST_DEFAULT_VALIDATION](ST%3A%3Autf_conversion#ST_DEFAULT_VALIDATION))</tt> | (14) |
| <tt>**void** set(**const** [std::wstring](http://en.cppreference.com/w/cpp/string/basic_string) &amp;init, [ST::utf_validation_t](ST%3A%3Autf_conversion#utf_validation_t) validation = [ST_DEFAULT_VALIDATION](ST%3A%3Autf_conversion#ST_DEFAULT_VALIDATION))</tt> | (15) |
| <tt>**void** set(**const** [std::u16string](http://en.cppreference.com/w/cpp/string/basic_string) &amp;init, [ST::utf_validation_t](ST%3A%3Autf_conversion#utf_validation_t) validation = [ST_DEFAULT_VALIDATION](ST%3A%3Autf_conversion#ST_DEFAULT_VALIDATION))</tt> | (16) |
| <tt>**void** set(**const** [std::u32string](http://en.cppreference.com/w/cpp/string/basic_string) &amp;init, [ST::utf_validation_t](ST%3A%3Autf_conversion#utf_validation_t) validation = [ST_DEFAULT_VALIDATION](ST%3A%3Autf_conversion#ST_DEFAULT_VALIDATION))</tt> | (17) |
| <tt>**void** set(**const** [std::u8string](http://en.cppreference.com/w/cpp/string/basic_string) &amp;init, [ST::utf_validation_t](ST%3A%3Autf_conversion#utf_validation_t) validation = [ST_DEFAULT_VALIDATION](ST%3A%3Autf_conversion#ST_DEFAULT_VALIDATION))</tt> | (18) |
| <tt>**void** set(**const** [std::string_view](http://en.cppreference.com/w/cpp/string/basic_string_view) &amp;init, [ST::utf_validation_t](ST%3A%3Autf_conversion#utf_validation_t) validation = [ST_DEFAULT_VALIDATION](ST%3A%3Autf_conversion#ST_DEFAULT_VALIDATION))</tt> | (19) |
| <tt>**void** set(**const** [std::wstring_view](http://en.cppreference.com/w/cpp/string/basic_string_view) &amp;init, [ST::utf_validation_t](ST%3A%3Autf_conversion#utf_validation_t) validation = [ST_DEFAULT_VALIDATION](ST%3A%3Autf_conversion#ST_DEFAULT_VALIDATION))</tt> | (20) |
| <tt>**void** set(**const** [std::u16string_view](http://en.cppreference.com/w/cpp/string/basic_string_view) &amp;init, [ST::utf_validation_t](ST%3A%3Autf_conversion#utf_validation_t) validation = [ST_DEFAULT_VALIDATION](ST%3A%3Autf_conversion#ST_DEFAULT_VALIDATION))</tt> | (21) |
| <tt>**void** set(**const** [std::u32string_view](http://en.cppreference.com/w/cpp/string/basic_string_view) &amp;init, [ST::utf_validation_t](ST%3A%3Autf_conversion#utf_validation_t) validation = [ST_DEFAULT_VALIDATION](ST%3A%3Autf_conversion#ST_DEFAULT_VALIDATION))</tt> | (22) |
| <tt>**void** set(**const** [std::u8string_view](http://en.cppreference.com/w/cpp/string/basic_string_view) &amp;init, [ST::utf_validation_t](ST%3A%3Autf_conversion#utf_validation_t) validation = [ST_DEFAULT_VALIDATION](ST%3A%3Autf_conversion#ST_DEFAULT_VALIDATION))</tt> | (23) |
| <tt>**void** set(**const** [std::filesystem::path](http://en.cppreference.com/w/cpp/filesystem/path) &amp;init)</tt> | (24) |

1. Reset the string to the empty string.  Equivalent to calling [clear](#clear)().
2. Set the string content to the first `size` bytes of the string pointed to by
   `cstr`.  The data pointed to by `cstr` is expected to be encoded as UTF-8.
3. Set the string content from the first `size` wide characters of the string
   pointed to by `wstr`.  The data pointed to by `wstr` is expected to be
   encoded as either UTF-16 or UTF-32, depending on your platform's wchar_t
   support.
4. Set the string content from the first `size` characters of the UTF-16
   string pointed to by `cstr`.
5. Set the string content from the first `size` characters of the UTF-32
   string pointed to by `cstr`.
6. Set the string content from the first `size` bytes of the UTF-8 string
   pointed to by `cstr`.
7. Set the string to the same value as `copy`.
8. Move the contents of `move` into this string object.
9. Set the string from the contents of `init`.  The data stored in `init` is
   expected to be encoded as UTF-8.
10. Move the contents of `init` into this string's internal UTF-8 buffer. The data
   stored in `init` will still be checked according to `validation`, and is
   expected to be encoded as UTF-8.
11. Set the string content from the wide character data provided in `init`.
   The data provided in `init` is expected to be encoded as either UTF-16 or
   UTF-32, depending on your platform's wchar_t support.
12. Set the string content from the UTF-16 data provided in `init`.
13. Set the string content from the UTF-32 data provided in `init`.
14. Set the string content from the string provided in `init`.  The string is
   expected to be encoded as UTF-8.
15. Set the string content from the wide string data provided in `init`.
   The string is expected to be encoded as either UTF-16 or UTF-32, depending
   on your platform's wchar_t support.
16. Set the string content from the UTF-16 string provided in `init`.
17. Set the string content from the UTF-32 string provided in `init`.
18. Set the string content from the UTF-8 string provided in `init`.
19. Set the string content from the string view captured in `view`.  The string is
   expected to be encoded as UTF-8.
20. Set the string content from the wide string view captured in `view`.
   The string is expected to be encoded as either UTF-16 or UTF-32, depending
   on your platform's wchar_t support.
21. Set the string content from the UTF-16 string view captured in `view`.
22. Set the string content from the UTF-32 stirng view captured in `view`.
23. Set the string content from the UTF-8 stirng view captured in `view`.
24. Set the string content from the filesystem path in `init`.

For the variants which take a size, if `size` is `ST_AUTO_SIZE`, the length of
the input will be determined as if with `strlen()` or equivalent.  

**Changed in 1.1:** Added `std::string`, `std::wstring`, and
`std::filesystem::path` overloads.

**Changed in 1.7:** Added `const char16_t *`, `const char32_t *`, `std::u16string`,
and `std::u32string` overloads.

**Changed in 2.0:** Added `std::*string_view` overloads.

**Changed in 2.2:** Added `const char8_t *` and `std::u8string*` overloads.

**Changed in 3.4:** Deprecated `null_t` overload.

**See also** [*(constructor)*](#ctor)(), [set_validated](#set_validated)(), [operator=](#operator_eq)(),
[from_utf8](#from_utf8)(), [from_utf16](#from_utf16)(), [from_utf32](#from_utf32)(),
[from_std_string](#from_std_string)(), [from_path](#from_path)()

------

<a name="set_validated"></a>
### ST::string::set_validated

| Signature |   |
|-----------|---|
| <tt>**void** set_validated(**const char** \*text, [size_t](http://en.cppreference.com/w/cpp/types/size_t) size)</tt> | (1) |
| <tt>**void** set_validated(**const char8_t** \*text, [size_t](http://en.cppreference.com/w/cpp/types/size_t) size)</tt> | (2) |
| <tt>**void** set_validated(**const** [ST::char_buffer](ST%3A%3Abuffer) &amp;buffer)</tt> | (3) |
| <tt>**void** set_validated([ST::char_buffer](ST%3A%3Abuffer) &amp;&amp;buffer)</tt> | (4) |

1. Set the string content from the validated UTF-8 data pointed to by `text`.
2. Set the string content from the validated UTF-8 data pointed to by `text`.
3. Set the string content from the validated UTF-8 buffer in `buffer`.
4. Move the validated UTF-8 buffer in `buffer` into the string's internal buffer.

**Since** string_theory 2.2.

**See also** [set](#set)(), [from_validated](#from_validated)()

------

<a name="size"></a>

| Signature |
|-----------|
| <tt>[size_t](http://en.cppreference.com/w/cpp/types/size_t) size() **const** **noexcept**</tt> |

Returns the size (in bytes) of the string data, not including the
nul-terminator.

**See also** [ST::buffer::size](ST%3A%3Abuffer#size)()

------

<a name="split"></a>
### ST::string::split

| Signature |   |
|-----------|---|
| <tt>[std::vector](http://en.cppreference.com/w/cpp/container/vector)&lt;*string*&gt; split(**char** split_char, [size_t](http://en.cppreference.com/w/cpp/types/size_t) max_splits = [ST_AUTO_SIZE](ST%3A%3Abuffer#ST_AUTO_SIZE), [ST::case_sensitivity_t](#case_sensitivity_t) cs = [case_sensitive](#case_sensitivity_t) **const**</tt> | (1) |
| <tt>[std::vector](http://en.cppreference.com/w/cpp/container/vector)&lt;*string*&gt; split(**const char** \*splitter, [size_t](http://en.cppreference.com/w/cpp/types/size_t) max_splits = [ST_AUTO_SIZE](ST%3A%3Abuffer#ST_AUTO_SIZE), [ST::case_sensitivity_t](#case_sensitivity_t) cs = [case_sensitive](#case_sensitivity_t) **const**</tt> | (2) |
| <tt>[std::vector](http://en.cppreference.com/w/cpp/container/vector)&lt;*string*&gt; split(**const** *string* &amp;splitter, [size_t](http://en.cppreference.com/w/cpp/types/size_t) max_splits = [ST_AUTO_SIZE](ST%3A%3Abuffer#ST_AUTO_SIZE), [ST::case_sensitivity_t](#case_sensitivity_t) cs = [case_sensitive](#case_sensitivity_t) **const**</tt> | (3) |
| <tt>[std::vector](http://en.cppreference.com/w/cpp/container/vector)&lt;*string*&gt; split(**const char8_t** \*splitter, [size_t](http://en.cppreference.com/w/cpp/types/size_t) max_splits = [ST_AUTO_SIZE](ST%3A%3Abuffer#ST_AUTO_SIZE), [ST::case_sensitivity_t](#case_sensitivity_t) cs = [case_sensitive](#case_sensitivity_t) **const**</tt> | (4) |

Split the string into pieces separated by `split_char` or `splitter`.  If
`max_splits` is not `ST_AUTO_SIZE` and there are more than `max_splits`
separators in the string, the extras will be preserved in the final
element of the returned vector.  Specifically, the maximum size of the
returned vector is `max_splits` + `1` elements.

Note that adjacent separators are treated individually:  Two instances of
`split_char` or `splitter` next to each other will result in an empty
string in the result.  If this string is empty, a vector with a single
empty string element will be returned.

**Changed in 2.2:** Added `const char8_t *` overload.

**See also** [tokenize](#tokenize)()

------

<a name="tokenize"></a>
### ST::string::tokenize

| Signature |
|-----------|
| <tt>[std::vector](http://en.cppreference.com/w/cpp/container/vector)&lt;*string*&gt; tokenize(**const char** \*delims = [ST_WHITESPACE](#ST_WHITESPACE)) **const** |

Split the string into pieces separated by any of the characters in `delims`.
Any sequence of adjacent delimiters will be treated as a single separator,
meaning that no elements of the returned vector will be empty.  If this
string is empty, an empty vector will be returned.

**See also** [split](#split)()

------

<a name="starts_with"></a>
### ST::string::starts_with

| Signature |   |
|-----------|---|
| <tt>**bool** starts_with(**const** *string* &amp;prefix, [ST::case_sensitivity_t](#case_sensitivity_t) cs = [case_sensitive](#case_sensitivity_t)) **const** **noexcept**</tt> | (1) |
| <tt>**bool** starts_with(**const char** \*prefix, [ST::case_sensitivity_t](#case_sensitivity_t) cs = [case_sensitive](#case_sensitivity_t)) **const** **noexcept**</tt> | (2) |
| <tt>**bool** starts_with(**const char8_t** \*prefix, [ST::case_sensitivity_t](#case_sensitivity_t) cs = [case_sensitive](#case_sensitivity_t)) **const** **noexcept**</tt> | (3) |

Return `true` if this string starts with `prefix`.  Equivalent to
[compare_n](#compare_n)(prefix, prefix.size(), cs) == `0`.

**Changed in 2.0:** Marked these functions `noexcept`.

**Changed in 2.2:** Added `const char8_t *` overload.

**See also** [compare_n](#compare_n)()

------

<a name="substr"></a>
### ST::string::substr

| Signature |
|-----------|
| <tt>*string* substr([ST_ssize_t](ST%3A%3Aconfig#public-types) start, [size_t](http://en.cppreference.com/w/cpp/types/size_t) size = [ST_AUTO_SIZE](ST%3A%3Abuffer#ST_AUTO_SIZE)) **const**</tt> |

Return a string whose contents are a copy of at most `size` bytes from this
string, starting at position `start`.  If `size` is `ST_AUTO_SIZE` or `start` +
`size` is greather than the size of the string, this will return the remainder
of the string from the starting position.  If `start` is negative, then the
starting position is relative to the end of the string.

**See also** [left](#left)(), [right](#right)()

------

<a name="to_bool"></a>
### ST::string::to_bool

| Signature |   |
|-----------|---|
| <tt>**bool** to_bool() **const** **noexcept**</tt> | (1) |
| <tt>**bool** to_bool([ST::conversion_result](ST%3A%3Aconversion_result) &amp;result) **const** **noexcept**</tt> | (2) |

Convert the string to a boolean.  If the string is either "true" or "false"
(case insensitive), those values are converted to the respective boolean
values.  Otherwise, this behaves like [to_int](#to_int)(), where a non-zero
result is treated as `true`.

Note that variant #1 has no way of reporting errors.  An empty string will
return `false`, as will any string which cannot be converted to based on the
rules described above.  For variant #2, The result of the conversion is
stored in `result`.

------

<a name="to_buffer"></a>
### ST::string::to_buffer

| Signature |   |
|-----------|---|
| ~~<tt>**void** to_buffer([ST::char_buffer](ST%3A%3Abuffer) &amp;result, **bool** utf8, [ST::utf_validation_t](ST%3A%3Autf_conversion#utf_validation_t) validation) **const**</tt>~~ | (1) |
| <tt>**void** to_buffer([ST::char_buffer](ST%3A%3Abuffer) &amp; result, **bool** utf8 = **true**, **bool** substitute_out_of_range = **true**) **const**</tt> | (2) |
| <tt>**void** to_buffer([ST::wchar_buffer](ST%3A%3Abuffer) &amp;result) **const** | (3) |
| <tt>**void** to_buffer([ST::utf16_buffer](ST%3A%3Abuffer) &amp;result) **const** | (4) |
| <tt>**void** to_buffer([ST::utf32_buffer](ST%3A%3Abuffer) &amp;result) **const** | (5) |

Conversion helpers for easier use in templates:
1. Deprecated alias for #2.
2. Convert the string content to a `char_buffer`.  If `utf8` is true, the buffer
   will be a copy of the string's internal UTF-8 buffer; otherwise, it will be
   converted to Latin-1.
2. Convert the string content to a `wchar_buffer`.  The string will be encoded
   as either UTF-16 or UTF-32 depending on your platform's wchar_t support.
   This is equivalent to `result = to_wchar()`.
3. Convert the string content to a `ST::utf16_buffer`.  This is equivalent to
   `result = to_utf16()`.
4. Convert the string content to a `ST::utf32_buffer`.  This is equivalent to
   `result = to_utf32()`.

**Since** string_theory 2.4.

**Changed in 3.0:**  Deprecated the `char_buffer` overload taking a
`utf_validation_t` and added the **bool** overload as a replacement.

**See also** [to_utf8](#to_utf8)(), [to_latin_1](#to_latin_1)(),
[to_wchar](#to_wchar)(), [to_utf16](#to_utf16)(), [to_utf32](#to_utf32)()

------

<a name="to_float"></a>
### ST::string::to_float

| Signature |   |
|-----------|---|
| <tt>**float** to_float() **const** **noexcept**</tt> | (1) |
| <tt>**float** to_float([ST::conversion_result](ST%3A%3Aconversion_result) &amp;result) **const** **noexcept**</tt> | (2) |
| <tt>**double** to_double() **const** **noexcept**</tt> | (3) |
| <tt>**double** to_double([ST::conversion_result](ST%3A%3Aconversion_result) &amp;result) **const** **noexcept**</tt> | (4) |

Convert the string to a floating-point number, in a manner similar to `strtod`.

Note that variants #1 and #3 hav no way of reporting errors.  An empty string
will return `0`, and a string with other characters not parseable as a number
will get partially converted, up to the first invalid character.  For variants
#2 and #4, The result of the conversion is stored in `result`.

------

<a name="to_int"></a>
### ST::string::to_int

| Signature |   |
|-----------|---|
| <tt>**short** to_short(**int** base = 0) **const** **noexcept**</tt> | (1) |
| <tt>**short** to_short([ST::conversion_result](ST%3A%3Aconversion_result) &amp;result, **int** base = 0) **const** **noexcept**</tt> | (2) |
| <tt>**int** to_int(**int** base = 0) **const** **noexcept**</tt> | (3) |
| <tt>**int** to_int([ST::conversion_result](ST%3A%3Aconversion_result) &amp;result, **int** base = 0) **const** **noexcept**</tt> | (4) |
| <tt>**long** to_long(**int** base = 0) **const** **noexcept**</tt> | (5) |
| <tt>**long** to_long([ST::conversion_result](ST%3A%3Aconversion_result) &amp;result, **int** base = 0) **const** **noexcept**</tt> | (6) |
| <tt>**long long** to_long_long(**int** base = 0) **const** **noexcept**</tt> | (7) |
| <tt>**long long** to_long_long([ST::conversion_result](ST%3A%3Aconversion_result) &amp;result, **int** base = 0) **const** **noexcept**</tt> | (8) |
| <tt>**unsigned short** to_ushort(**int** base = 0) **const** **noexcept**</tt> | (9) |
| <tt>**unsigned short** to_ushort([ST::conversion_result](ST%3A%3Aconversion_result) &amp;result, **int** base = 0) **const** **noexcept**</tt> | (10) |
| <tt>**unsigned int** to_uint(**int** base = 0) **const** **noexcept**</tt> | (11) |
| <tt>**unsigned int** to_uint([ST::conversion_result](ST%3A%3Aconversion_result) &amp;result, **int** base = 0) **const** **noexcept**</tt> | (12) |
| <tt>**unsigned long** to_ulong(**int** base = 0) **const** **noexcept**</tt> | (13) |
| <tt>**unsigned long** to_ulong([ST::conversion_result](ST%3A%3Aconversion_result) &amp;result, **int** base = 0) **const** **noexcept**</tt> | (14) |
| <tt>**unsigned long long** to_ulong_long(**int** base = 0) **const** **noexcept**</tt> | (15) |
| <tt>**unsigned long long** to_ulong_long([ST::conversion_result](ST%3A%3Aconversion_result) &amp;result, **int** base = 0) **const** **noexcept**</tt> | (16) |

Convert the string to an integer.  If `base` is `0`, this function will try
to guess the base in a similar manner to `strtol` or `strtoul`.

Note that variants without an `ST::conversion_result &` parameter have no way
of reporting errors.  An empty string will return `0`, and a string with other
characters not in the specified `base` will get partially converted, up to the
first invalid character.  For variants with a `conversion_result` parameter,
the result of the conversion is stored in `result`.

**Changed in 3.2:** Added (`unsigned`) `short`, `long`, `long long` conversions.

------

<a name="to_int64"></a>
### ST::string::to_int64

| Signature |   |
|-----------|---|
| <tt>~~**int64_t** to_int64(**int** base = 0) **const** **noexcept**~~</tt> | (1) |
| <tt>~~**int64_t** to_int64([ST::conversion_result](ST%3A%3Aconversion_result) &amp;result, **int** base = 0) **const** **noexcept**~~</tt> | (2) |
| <tt>~~**uint64_t** to_uint64(**int** base = 0) **const** **noexcept**~~</tt> | (3) |
| <tt>~~**uint64_t** to_uint64([ST::conversion_result](ST%3A%3Aconversion_result) &amp;result, **int** base = 0) **const** **noexcept**~~</tt> | (4) |

Convert the string to a 64-bit integer.  If `base` is `0`, this function will
try to guess the base in a similar manner to `strtoll` or `strtoull`.

Note that variants without an `ST::conversion_result &` parameter have no way
of reporting errors.  An empty string will return `0`, and a string with other
characters not in the specified `base` will get partially converted, up to the
first invalid character.  For variants with a `conversion_result` parameter,
the result of the conversion is stored in `result`.

**Deprecated in** string_theory 4.0.

------

<a name="to_latin_1"></a>
### ST::string::to_latin_1

| Signature |   |
|-----------|---|
| ~~<tt>[ST::char_buffer](ST%3A%3Abuffer) to_latin_1([ST::utf_validation_t](ST%3A%3Autf_conversion#utf_validation_t) validation) **const**</tt>~~ | (1) |
| <tt>[ST::char_buffer](ST%3A%3Abuffer) to_latin_1(**bool** substitute_out_of_range = **true**) **const**</tt> | (2) |

Convert the string content to Latin-1 / ISO-8859-1.  Any characters outside
of the Latin-1 range will be replaced by `?` if `substitute_out_of_range` is
`true`, or will throw a [ST::unicode_error](ST%3A%3Aunicode_error) otherwise.

**Changed in 3.0:**  Deprecated the overload taking `utf_validation_t`
and added the **bool** overload as a replacement.

------

<a name="to_lower"></a>
### ST::string::to_lower

| Signature |
|-----------|
| <tt>*string* to_lower() **const**</tt> |

Returns a copy of this string with all 7-bit ASCII characters converted
to lower-case.

------

<a name="to_std_string"></a>
### ST::string::to_std_string

| Signature |   |
|-----------|---|
| ~~<tt>[std::string](http://en.cppreference.com/w/cpp/string/basic_string) to_std_string(**bool** utf8, [ST::utf_validation_t](ST%3A%3Autf_conversion#utf_validation_t) validation) **const**</tt>~~ | (1) |
| <tt>[std::string](http://en.cppreference.com/w/cpp/string/basic_string) to_std_string(**bool** utf8 = **true**, **bool** substitute_out_of_range = **true**) **const**</tt> | (2) |
| <tt>[std::wstring](http://en.cppreference.com/w/cpp/string/basic_string) to_std_wstring() **const**</tt> | (3) |
| <tt>[std::u16string](http://en.cppreference.com/w/cpp/string/basic_string) to_std_u16string() **const**</tt> | (4) |
| <tt>[std::u32string](http://en.cppreference.com/w/cpp/string/basic_string) to_std_u32string() **const**</tt> | (5) |
| <tt>[std::u8string](http://en.cppreference.com/w/cpp/string/basic_string) to_std_u8string() **const**</tt> | (6) |
| ~~<tt>**void** to_std_string([std::string](http://en.cppreference.com/w/cpp/string/basic_string) &amp;result, **bool** utf8, [ST::utf_validation_t](ST%3A%3Autf_conversion#utf_validation_t) validation) **const**</tt>~~ | (7) |
| <tt>**void** to_std_string([std::string](http://en.cppreference.com/w/cpp/string/basic_string) &amp;result, **bool** utf8 = **true**, **bool** substitute_out_of_range = **true**) **const**</tt> | (8) |
| <tt>**void** to_std_string([std::wstring](http://en.cppreference.com/w/cpp/string/basic_string) &amp;result) **const** | (9) |
| <tt>**void** to_std_string([std::u16string](http://en.cppreference.com/w/cpp/string/basic_string) &amp;result) **const** | (10) |
| <tt>**void** to_std_string([std::u32string](http://en.cppreference.com/w/cpp/string/basic_string) &amp;result) **const** | (11) |
| <tt>**void** to_std_string([std::u8string](http://en.cppreference.com/w/cpp/string/basic_string) &amp;result) **const** | (12) |

1. Deprecated alias for #2.
2. Convert the string content to a `std::string`.  If `utf8` is true, the data will
   be converted as UTF-8; otherwise, it will be converted as Latin-1.
3. Convert the string content to a `std::wstring`.  The string will be encoded
   as either UTF-16 or UTF-32 depending on your platform's wchar_t support.
4. Convert the string content to a UTF-16 encoded `std::u16string`.
5. Convert the string content to a UTF-32 encoded `std::u32string`.
6. Convert the string content to a UTF-8 encoded `std::u8string`.
7. Deprecated alias for #8.
8. Convenience wrapper for #2 for easier use in templates.
9. Convenience wrapper for #3 for easier use in templates.
10. Convenience wrapper for #4 for easier use in templates.
11. Convenience wrapper for #5 for easier use in templates.
12. Convenience wrapper for #6 for easier use in templates.

**Since** string_theory 1.1.

**Changed in 1.7:** Added `std::u16string` and `std::u32string` variants.

**Changed in 2.0:** Added variants taking an output reference for easier use
within templates and other generic code.

**Changed in 2.2:** Added `std::u8string` variants.

**Changed in 3.0:** Deprecated `std::string` overloads taking a
`utf_validation_t` and added the **bool** overloads as a replacement.

------

<a name="to_path"></a>
### ST::string::to_path

| Signature |
|-----------|
| <tt>[std::filesystem::path](http://en.cppreference.com/w/cpp/filesystem/path) to_path() **const**</tt> |

Convert the string to a filesystem path using the system's default path
encoding.

**Since** string_theory 1.1.

------

<a name="to_upper"></a>
### ST::string::to_upper

| Signature |
|-----------|
| <tt>*string* to_upper() **const**</tt> |

Returns a copy of this string with all 7-bit ASCII characters converted
to upper-case.

------

<a name="to_utf8"></a>
### ST::string::to_utf8

| Signature |
|-----------|
| <tt>[ST::char_buffer](ST%3A%3Abuffer) to_utf8() **const** **noexcept**</tt> |

Return a copy of the internal UTF-8 string data buffer.

------

<a name="to_utf16"></a>
### ST::string::to_utf16

| Signature |
|-----------|
| <tt>[ST::utf16_buffer](ST%3A%3Abuffer) to_utf16() **const**</tt> |

Convert the string content to UTF-16.

------

<a name="to_utf32"></a>
### ST::string::to_utf32

| Signature |
|-----------|
| <tt>[ST::utf32_buffer](ST%3A%3Abuffer) to_utf32() **const**</tt> |

Convert the string content to UTF-32.

------

<a name="to_wchar"></a>
### ST::string::to_wchar

| Signature |
|-----------|
| <tt>[ST::wchar_buffer](ST%3A%3Abuffer) to_wchar() **const**</tt> |

Convert the string content to a wchar_t buffer.  The buffer is encoded either
as UTF-16 or UTF-32, depending on your platform's wchar_t support.

------

<a name="trim"></a>
### ST::string::trim

| Signature |
|-----------|
| <tt>*string* trim(**const char** \*charset = [ST_WHITESPACE](#ST_WHITESPACE)) **const**</tt> |

Return a string which has any characters found in `charset` removed from both
the left and right sides of the string.

**See also** [trim_left](#trim_left)(), [trim_right](#trim_right)()

------

<a name="trim_left"></a>
### ST::string::trim_left

| Signature |
|-----------|
| <tt>*string* trim_left(**const char** \*charset = [ST_WHITESPACE](#ST_WHITESPACE)) **const** |

Return a string which has any characters found in `charset` removed from the
left side of the string.

**See also** [trim](#trim)()

------

<a name="trim_right"></a>
### ST::string::trim_right

| Signature |
|-----------|
| <tt>*string* trim_right(**const char** \*charset = [ST_WHITESPACE](#ST_WHITESPACE)) **const**</tt> |

Return a string which has any characters found in `charset` removed from the
right side of the string.

**See also** [trim](#trim)()

------

<a name="u8_str"></a>
### ST::string::u8_str

| Signature |   |
|-----------|---|
| <tt>**const char8_t** \*u8_str() **const** **noexcept**</tt> | (1) |
| <tt>**const char8_t** \*u8_str(**const char8_t** \*substitute) **const** **noexcept**</tt> | (2) |

Returns a pointer to the stored UTF-8 string data.  This buffer should always
be nul-terminated, so it's safe to use in functions which require C-style
string buffers.

For variant #2, If this string is empty, the pointer provided in `substitute`
will be returned instead.

**Since** string_theory 2.2.

------

<a name="view"></a>
### ST::string::view

| Signature |
|-----------|
|  <tt>[std::string_view](http://en.cppreference.com/w/cpp/string/basic_string_view) view([size_t](http://en.cppreference.com/w/cpp/types/size_t) start = 0, [size_t](http://en.cppreference.com/w/cpp/types/size_t) length = [ST_AUTO_SIZE](ST%3A%3Abuffer#ST_AUTO_SIZE)) **const**</tt>

Return a [std::string_view](http://en.cppreference.com/w/cpp/string/basic_string_view)
into part or all of the string's content.

**Since** string_theory 2.0.

------


## Related Non-Member Documentation

<a name="equal_i"></a>
### ST::equal_i
~~~c++
struct equal_i
{
    bool operator()(const string &left, const string &right) const noexcept
};
~~~

Functor object which returns true for case-insensitive string comparisons
where the `left` string is equal to the `right` string.  This is designed
for STL-style containers which need case-insensitive ordering.

**See also** struct [hash_i](#hash_i), struct [less_i](#less_i),
struct [equal_i](#equal_i), [operator==](#operator_cmp)()

------

<a name="hash"></a>
### ST::hash
~~~c++
struct hash
{
    size_t operator()(const string &str) const noexcept;
};

namespace std
{
    template <>
    struct hash<ST::string>
    {
         size_t operator()(const ST::string &str) const noexcept;
    };
}
~~~

Functor object which returns a reasonable hash for the provided string.  This
is designed for STL-style containers which use hashing for indexes, e.g.
`std::unordered_map`.

The `std::hash` specialization is also provided for convenience for using
`ST::string` objects in hash containers without needing to explicitly use
the `ST::hash` object for hashing.

**Changed in 1.7:** Added `std::hash` specialization.

**See also** struct [hash_i](#hash_i)

------

<a name="hash_i"></a>
### ST::hash_i
~~~c++
struct hash_i
{
    size_t operator()(const string &str) const noexcept;
};
~~~

Functor object which returns a reasonable case-insensitive hash for the
provided string.  This is designed for STL-style containers which use hashing
for indexes, e.g. `std::unordered_map`.

**See also** struct [hash](#hash), struct [less_i](#less_i),
struct [equal_i](#equal_i)

------

<a name="less_i"></a>
### struct ST::less_i
~~~c++
struct less_i
{
    bool operator()(const string &left, const string &right) const noexcept
};
~~~

Functor object which returns true for case-insensitive string comparisons
where the `left` string is less than the `right` string.  This is designed
for STL-style containers which need case-insensitive ordering.

**See also** struct [hash_i](#hash_i), struct [less_i](#less_i),
struct [equal_i](#equal_i), [operator&lt;](#operator_cmp)()

------

<a name="operator_plus"></a>
### ST::operator+

| Signature |   |
|-----------|---|
| <tt>*string* **operator**+(**const** *string* &amp;left, **const** *string* &amp;right)</tt> | (1) |
| <tt>*string* **operator**+(**const** *string* &amp;left, **const char** \*right)</tt> | (2) |
| <tt>*string* **operator**+(**const char** \*left, **const** *string* &amp;right)</tt> | (3) |
| <tt>*string* **operator**+(**const** *string* &amp;left, **const wchar_t** \*right)</tt> | (4) |
| <tt>*string* **operator**+(**const wchar_t** \*left, **const** *string* &amp;right)</tt> | (5) |
| <tt>*string* **operator**+(**const** *string* &amp;left, **const char16_t** \*right)</tt> | (6) |
| <tt>*string* **operator**+(**const char16_t** \*left, **const** *string* &amp;right)</tt> | (7) |
| <tt>*string* **operator**+(**const** *string* &amp;left, **const char32_t** \*right)</tt> | (8) |
| <tt>*string* **operator**+(**const char32_t** \*left, **const** *string* &amp;right)</tt> | (9) |
| <tt>*string* **operator**+(**const** *string* &amp;left, **const char8_t** \*right)</tt> | (10) |
| <tt>*string* **operator**+(**const char8_t** \*left, **const** *string* &amp;right)</tt> | (11) |
| <tt>*string* **operator**+(**const** *string* &amp;left, **char** right)</tt> | (12) |
| <tt>*string* **operator**+(**const** *string* &amp;left, **wchar_t** right)</tt> | (13) |
| <tt>*string* **operator**+(**const** *string* &amp;left, **char16_t** right)</tt> | (14) |
| <tt>*string* **operator**+(**const** *string* &amp;left, **char32_t** right)</tt> | (15) |
| <tt>*string* **operator**+(**char** left, **const** *string* &amp;right)</tt> | (16) |
| <tt>*string* **operator**+(**wchar_t** left, **const** *string* &amp;right)</tt> | (17) |
| <tt>*string* **operator**+(**char16_t** left, **const** *string* &amp;right)</tt> | (18) |
| <tt>*string* **operator**+(**char32_t** left, **const** *string* &amp;right)</tt> | (19) |

Returns a string which is the concatenation of `left` and `right`.

**Changed in 1.6:** Added overloads 12-19 to concatenate individual characters.

**Changed in 1.7:** Added `const char16_t *` and `const char32_t *` overloads.

**Changed in 2.2:** Added `const char8_t *` overloads.

**See also** [operator+=](#operator_pluseq)()

------

<a name="operator_cmp_nm"></a>
### ST::string non-member comparison operators

| Signature |   |
|-----------|---|
| ~~<tt>**bool** **operator**==(**const** [ST::null_t](ST%3A%3Abuffer#null_t) &amp;, **const** *string* &amp;right) **noexcept**</tt>~~ | (1) |
| ~~<tt>**bool** **operator**!=(**const** [ST::null_t](ST%3A%3Abuffer#null_t) &amp;, **const** *string* &amp;right) **noexcept**</tt>~~ | (2) |

1. Returns `right.empty()`.
2. Returns `!right.empty()`.

**Changed in 3.4:** Deprecated `null_t` overloads.

**See also** [operator==](#operator_cmp)()

------

<a name="operator_st"></a>
### ST::literals::operator"" _st

~~~c++
using namespace ST::literals;
~~~

| Signature |   |
|-----------|---|
| <tt>*ST::string* **operator**"" _st(**const char** \*str, [size_t](http://en.cppreference.com/w/cpp/types/size_t) size)</tt> | (1) |
| <tt>*ST::string* **operator**"" _st(**const wchar_t** \*str, [size_t](http://en.cppreference.com/w/cpp/types/size_t) size)</tt> | (2) |
| <tt>*ST::string* **operator**"" _st(**const char16_t** \*str, [size_t](http://en.cppreference.com/w/cpp/types/size_t) size)</tt> | (3) |
| <tt>*ST::string* **operator**"" _st(**const char32_t** \*str, [size_t](http://en.cppreference.com/w/cpp/types/size_t) size)</tt> | (4) |
| <tt>*ST::string* **operator**"" _st(**const char8_t** \*str, [size_t](http://en.cppreference.com/w/cpp/types/size_t) size)</tt> | (5) |

User-defined literal operator to convert string literals to ST::string
objects efficiently.

1. The string literal should be encoded as UTF-8.
   
   Because this operator assumes UTF-8 data, it is as efficient as using
   [ST_LITERAL](#ST_LITERAL)() to construct the string.
2. The string literal should be encoded as either UTF-16
   or UTF-32, depending on your platform's wchar_t support.
3. The string literal should be encoded as UTF-16.
4. The string literal should be encoded as UTF-32.
4. The string literal should be encoded as UTF-8.

**Changed in 2.2:** Added `const char8_t *` overload.

**Changed in 3.0:** Moved these to the `ST::literals` namespace to avoid
polluting the global namespace.

**See also** [ST_LITERAL](#ST_LITERAL)(), [from_utf8](#from_utf8)(),
[from_wchar](#from_wchar)(), [from_utf16](#from_utf16)(), [from_utf32](#from_utf32)()

------


## Macro Documentation

<a name="ST_LITERAL"></a>
### ST_LITERAL(str)
~~~c++
#define ST_LITERAL(str)  ...
~~~

Construct an `ST::string` from static UTF-8 data in an efficient manner.  This
bypasses the normal constructor size and validity checks to construct the
string object directly (at compile time), making it much faster than the
[string](#ctor)("...") or [from_utf8](#from_utf8)("...") constructors.

**See also** [operator"" _st](#operator_st)()

------

<a name="ST_WHITESPACE"></a>
### ST_WHITESPACE
~~~c++
#define ST_WHITESPACE " \t\r\n"
~~~

A default set of whitespace characters, useful for trimming and tokenizing
strings.

**See also** [trim](#trim)(), [tokenize](#tokenize)()
