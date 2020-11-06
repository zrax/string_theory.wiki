# ST::buffer&lt;char_T&gt;

## Headers
~~~c++
#include <string_theory/char_buffer>
~~~

## Template Parameters

| Type | Description |
|------|-------------|
| `char_T` | Character type.  Usually one of `char`, `wchar_t`, `char16_t`, or `char32_t` |

## Public Types

| Member Type | Definition |
|-------------|------------|
| `size_type` | <tt>[size_t](http://en.cppreference.com/w/cpp/types/size_t)</tt> |
| `difference_type` | <tt>[ptrdiff_t](http://en.cppreference.com/w/cpp/types/ptrdiff_t)</tt> |
| `value_type` | <tt>char_T</tt> |
| `pointer` | <tt>value_type \*</tt> |
| `const_pointer` | <tt>**const** value_type \*</tt> |
| `reference` | <tt>value_type &amp;</tt> |
| `const_reference` | <tt>**const** value_type &amp;</tt> |
| `iterator` | <tt>value_type \*</tt> |
| `const_iterator` | <tt>**const** value_type \*</tt> |
| `reverse_iterator` | <tt>[std::reverse_iterator](http://en.cppreference.com/w/cpp/iterator/reverse_iterator)&lt;iterator&gt;</tt> |
| `const_reverse_iterator` | <tt>[std::reverse_iterator](http://en.cppreference.com/w/cpp/iterator/reverse_iterator)&lt;const_iterator&gt;</tt> |

| Type | Definition |
|------|------------|
| `ST::char_buffer` | <tt>ST::buffer&lt;**char**&gt;</tt> |
| `ST::wchar_buffer` | <tt>ST::buffer&lt;**wchar_t**&gt;</tt> |
| `ST::utf16_buffer` | <tt>ST::buffer&lt;**char16_t**&gt;</tt> |
| `ST::utf32_buffer` | <tt>ST::buffer&lt;**char32_t**&gt;</tt> |

## Public Functions

| Name | Summary |
|------|---------|
| [*(constructor)*](#ctor) | Constructor for character buffers |
| [*(destructor)*](#dtor) | Destructor for character buffers |
| [compare](#compare) | Compare buffer content lexicographically |
| [compare_n](#compare_n) | Compare N characters of buffer content lexicographically |
| [operator=](#operator_eq) | Assignment operator |
| [operator==<br />operator!=<br />operator&lt;](#operator_cmp) | Comparison operators |
| [data](#data) | Access the character buffer data |
| [c_str](#c_str) | Get a C-style pointer to the character buffer data |
| [size](#size) | Return the number of characters stored in the buffer |
| [clear](#clear) | Reset the buffer to the empty state (`size() == 0`) |
| [empty<br>~~is_empty~~](#empty) | Determine if the buffer is empty (`size() == 0`) |
| [operator\[\]](#operator_index) | Direct character access |
| [at](#at) | Direct character access |
| [front](#front) | Access the first character in the buffer |
| [back](#back) | Access the last character in the buffer |
| [begin<br>cbegin](#begin) | Get an iterator to the beginning of the buffer |
| [end<br>cend](#end) | Get an iterator to the end of the buffer |
| [rbegin<br>crbegin](#rbegin) | Get a reverse iterator to the beginning of the buffer |
| [rend<br>crend](#rend) | Get a reverse iterator to the end of the buffer |
| [allocate](#allocate) | Allocate uninitialized space for the buffer to be filled in |
| [~~create_writable_buffer~~](#create_writable_buffer) | Create and return a writable pointer to the buffer |
| [to_std_string](#to_std_string) | Convert the buffer to a `std::basic_string<char_T>` |
| [view](#view) | Create a `std::string_view` of all or part of the buffer |
| [~~operator std::basic_string_view<char_T>~~](#operator_string_view) | Implicit conversion to `std::string_view` |

## Static Public Members

| Name | Summary |
|------|---------|
| [strlen](#strlen) | Generic string length utility for templates |

## Related Non-Members

| Name | Summary |
|------|---------|
| [struct null_t](#null_t) | Null type for constructing empty objects efficiently |
| [operator==<br />operator!=](#operator_cmp_nm) | Comparison operator overloads |
| [operator"" _stbuf](#operator_stbuf) | ST::buffer user-defined literal operator |

## Macros

| Name | Summary |
|------|---------|
| [ST_AUTO_SIZE](#ST_AUTO_SIZE) | Special value to indicate that a size should be calculated automatically |
| [ST_CHAR_LITERAL](#ST_CHAR_LITERAL) | Efficient construction of `ST::char_buffer` literals |
| [ST_UTF16_LITERAL](#ST_UTF16_LITERAL) | Efficient construction of `ST::utf16_buffer` literals |
| [ST_UTF32_LITERAL](#ST_UTF32_LITERAL) | Efficient construction of `ST::utf16_buffer` literals |
| [ST_WCHAR_LITERAL](#ST_WCHAR_LITERAL) | Efficient construction of `ST::wchar_buffer` literals |

## Details

The `ST::buffer<char_T>` class provides basic storage for a contiguous
sequence of characters.  This is used internally by [ST::string](ST%3A%3Astring),
as well as a storage area for the various UTF conversion results.  It can also
be used by itself as a way to store characters in various encodings; for
example, [ST::wchar_buffer](#public-types) objects may provide convenient
storage for Win32 APIs which use the `wchar_t` variants.

Note that `ST::buffer` objects are meant to be used primarily as storage, not
for string manipulation.  You should convert the buffer to an [ST::string](ST%3A%3Astring)
in order to use the normal string methods on the data.  However, when constructing
strings from various sources (such as reading from a file), it may be more
convenient to create the buffer with the [allocate](#allocate)() method, and then
fill in the data directly before passing it off to an [ST::string](ST%3A%3Astring).

Unlike [ST::string](ST%3A%3Astring), `ST::buffer` objects are not necessarily
immutable or re-entrant.  It is not recommended to share buffer objects across
multiple threads without locking.

**Implementation Note:** `ST::buffer` is a short-string optimized data type.
This means that buffers smaller than the buffer size (currently 11-15 `char_T`
code units depending on the size of `char_T`, plus one for the nul-terminator)
will exist purely on the stack with no associated heap data.


## Member Documentation

<a name="ctor"></a>
### ST::buffer Constructors

| Signature |   |
|-----------|---|
| <tt>buffer() **noexcept**</tt> | (1) |
| <tt>buffer(**const** [ST::null_t](#null_t) &amp;) **noexcept**</tt> | (2) |
| <tt>buffer(**const** *buffer*&lt;[char_T](#template-parameters)&gt; &amp;copy)</tt> | (3) |
| <tt>buffer(*buffer*&lt;[char_T](#template-parameters)&gt; &amp;&amp;move) **noexcept**</tt> | (4) |
| <tt>buffer(**const** [char_T](#template-parameters) \*data, [size_t](http://en.cppreference.com/w/cpp/types/size_t) size)</tt> | (5) |
| <tt>buffer([size_t](http://en.cppreference.com/w/cpp/types/size_t) count, [char_T](#template-parameters) fill)</tt> | (6) |

1. Default constructor for character buffers.  Creates an empty buffer.
2. Shortcut constructor for empty character buffers.  This is equivalent to the
   empty constructor [1].
3. Copy constructor.  Creates a new buffer with the same contents as `copy`.
4. Move constructor.  Moves the contents of `move` into this object.
5. Creates a new buffer with a copy of the first `size` characters pointed to by
   `data`.  This will make a *copy* of the data buffer, so the original is safe
   to delete or modify after the object is constructed.
6. Create a buffer of size `count` and pre-fill it with the specified `fill`
   character.

**Changed in 3.0:**  Added overload #6 to construct a buffer with a fill
character.

**See also** [operator=](#operator_eq)()

------

<a name="dtor"></a>
### ST::buffer Destructor

| Signature |
|-----------|
| <tt>~buffer&lt;[char_T](#template-parameters)&gt;() **noexcept**</tt> |

Destroys the buffer, freeing any associated memory.

------

<a name="at"></a>
### ST::buffer::at

| Signature |   |
|-----------|---|
| <tt>[char_T](#template-parameters) &amp;at([size_t](http://en.cppreference.com/w/cpp/types/size_t) index)</tt> | (1) |
| <tt>**const** [char_T](#template-parameters) &amp;at([size_t](http://en.cppreference.com/w/cpp/types/size_t) index) **const**</tt> | (2) |

Returns a reference to the character at position `index` with bounds checking.
If the provided `index` is &gt;= the buffer's `size()`, a
<tt>[std::out_of_range](http://en.cppreference.com/w/cpp/error/out_of_range)</tt>
exception will be thrown.

**Since** string_theory 2.0.

------

<a name="allocate"></a>
### ST::buffer::allocate

| Signature |   |
|-----------|---|
| <tt>**void** allocate([size_t](http://en.cppreference.com/w/cpp/types/size_t) size)</tt> | (1) |
| ~~<tt>**void** allocate([size_t](http://en.cppreference.com/w/cpp/types/size_t) size, **int** fill)</tt>~~<br /><tt>**void** allocate([size_t](http://en.cppreference.com/w/cpp/types/size_t) size, [char_T](#template-parameters) fill)</tt> | (2) |

1. Allocate (uninitialized) storage for `size` `char_T` characters, plus one
   space for the terminating nul character.
2. Allocate storage for `size` `char_T` characters and initialize it with
   the specified `fill` character.

This method will allocate a new storage buffer within the `ST::buffer` object,
with enough space for the given `size` plus the terminating nul character.  If
the buffer already had any existing content, that content will be destroyed.

This is primarily useful in constructing buffers that can be populated from
external sources more efficiently than storing the data elsewhere and then
converting it to a `ST::buffer` or [ST::string](ST%3A%3Astring).

Note that unlike `create_writable_buffer` from string_theory 1.0, this method
will nul-terminate the internal buffer, even if the rest of the buffer is left
uninitialized as with the first variant.

**Example**

~~~c++
ST::string read_string(FILE *stream)
{
    ST::char_buffer result;
    uint32_t size;
    size_t nread = fread(&size, sizeof(size), 1, stream);
    assert(nread == sizeof(size));
    result.allocate(size);
    nread = fread(result.data(), sizeof(char), size, stream);
    return ST::string::from_utf8(result);
}
~~~

**Since** string_theory 2.0.

**Changed in 3.0:**  Change type of `fill` parameter in overload #2 to
[char_T](#template-parameters).

------

<a name="back"></a>
### ST::buffer::back

| Signature |   |
|-----------|---|
| <tt>[char_T](#template-parameters) &amp;back() **noexcept**</tt> | (1) |
| <tt>**const** [char_T](#template-parameters) &amp;back() **const** **noexcept**</tt> | (2) |

Returns a reference to the last character in the buffer.  If the buffer is
empty, this will be a reference to the terminating nul character.

**Since** string_theory 2.0.

------

<a name="begin"></a>
### ST::buffer::begin

| Signature |   |
|-----------|---|
| <tt>[iterator](#public-types) begin() **noexcept**</tt> | (1) |
| <tt>[const_iterator](#public-types) begin() **const** **noexcept**</tt> | (2) |
| <tt>[const_iterator](#public-types) cbegin() **const** **noexcept**</tt> | (3) |

Return an iterator to the beginning of the buffer.

**Since** string_theory 2.0.

**See also** [end](#end)()

------

<a name="c_str"></a>
### ST::buffer::c_str

| Signature |   |
|-----------|---|
| <tt>**const** [char_T](#template-parameters) \*c_str() **const** **noexcept**</tt> | (1) |
| <tt>**const** [char_T](#template-parameters) \*c_str(**const** [char_T](#template-parameters) \*substitute) **const** **noexcept**</tt> | (2) |

Returns a pointer to the stored character data.  This buffer should always
be nul-terminated, so it's safe to use in functions which require C-style
string buffers.

For variant #2, If this buffer is empty, the pointer provided in `substitute`
will be returned instead.

**Since** string_theory 2.3.

**See also** [data](#data)()

------

<a name="clear"></a>
### ST::buffer::clear

| Signature |
|-----------|
| <tt>**void** clear() **noexcept**</tt> |

Clear the buffer data, resetting this buffer to the empty state.

**Since** string_theory 3.4

**See also** [empty](#empty)()

------

<a name="compare"></a>
### ST::buffer::compare

| Signature |   |
|-----------|---|
| <tt>**static** **int** compare(**const** [char_T](#template-parameters) \*left, [size_t](http://en.cppreference.com/w/cpp/types/size_t) lsize, **const** [char_T](#template-parameters) \*right, [size_t](http://en.cppreference.com/w/cpp/types/size_t) rsize) **noexcept**</tt> | (1) |
| <tt>**static** **int** compare(**const** [char_T](#template-parameters) \*left, [size_t](http://en.cppreference.com/w/cpp/types/size_t) lsize, **const** [char_T](#template-parameters) \*right, [size_t](http://en.cppreference.com/w/cpp/types/size_t) rsize, [size_t](http://en.cppreference.com/w/cpp/types/size_t) maxlen) **noexcept**</tt> | (2) |
| <tt>**int** compare(**const** *buffer*&lt;[char_T](#template-parameters)&gt; &amp;other) **const** **noexcept**</tt> | (3) |
| <tt>**int** compare(**const** [char_T](#template-parameters) \*str) **const** **noexcept**</tt> | (4) |

1. Compare two `char_T` strings lexicographically, in a manner similar to
   `strcmp`.  The size of both input strings must be known and specified.
   This function returns a value less than, equal to or greater than `0`
   depending on the ordering or equality of the inputs.  This comparison is
   safe on strings with embedded nul characters.
2. Compare two `char_T` strings lexicographically.  This is similar to
   overload #1, but also takes a maximum number of characters to compare,
   which may be less than the length of both input strings.  This comparison
   is safe on strings with embedded nul characters.
3. Compare this buffer to `other` lexicographically in a manner similar
   to `strcmp`.  This comparison is safe on buffers with embedded nul
   characters.
4. Compare this buffer to `str` lexicographically in a manner similar to
   `strcmp`.  The array pointed to by `str` must be nul-terminated.

**Since** string_theory 3.0

**See also** [operator==](#operator_cmp)(), [operator&lt;](#operator_cmp)(),
[compare_n](#compare_n)()

------

<a name="compare_n"></a>
### ST::buffer::compare_n

| Signature |   |
|-----------|---|
| <tt>**int** compare_n(**const** *buffer*&lt;[char_T](#template-parameters)&gt; &amp;other, [size_t](http://en.cppreference.com/w/cpp/types/size_t) count) **const** **noexcept**</tt> | (1) |
| <tt>**int** compare_n(**const** [char_T](#template-parameters) \*str, [size_t](http://en.cppreference.com/w/cpp/types/size_t) count) **const** **noexcept**</tt> | (2) |

1. Compare up to the first `count` characters of this buffer to `other`
   lexicographically in a manner similar to `strncmp`.  This comparison is
   safe on buffers with embedded nul characters.
2. Compare up to the first `count` characters of this buffer to `str`
   lexicographically in a manner similar to `strncmp`.  The array pointed to
   by `str` must be nul-terminated.

**Since** string_theory 3.0

**See also** [compare](#compare)()

------

<a name="create_writable_buffer"></a>
### ST::buffer::create_writable_buffer [removed]

| Signature |
|-----------|
| ~~<tt>[char_T](#template-parameters) \*create_writable_buffer([size_t](http://en.cppreference.com/w/cpp/types/size_t) size)</tt>~~ |

**NOTE:** This method is deprecated in 2.0 and should not be used in new code.
Instead, use [allocate](#allocate)() and directly fill in the buffer with
the provided accessors.

**Deprecated in** string_theory 2.0.

**Removed in** string_theory 3.0.

------

<a name="data"></a>
### ST::buffer::data()

| Signature |   |
|-----------|---|
| <tt>[char_T](#template-parameters) \*data() **noexcept**</tt> | (1) |
| <tt>**const** [char_T](#template-parameters) \*data() **const** **noexcept**</tt> | (2) |

Returns a pointer to the first stored character in the buffer.

**Changed in 2.0**: Added non-const method.

**See also** [c_str](#c_str)()

------

<a name="empty"></a>
### ST::buffer::empty()

| Signature |   |
|-----------|---|
| <tt>**bool** empty() **const** **noexcept**</tt> | (1) |
| ~~<tt>**bool** is_empty() **const** **noexcept**</tt>~~ | (2) |

Returns true if this buffer is empty (has no characters).  Note that even
for an empty buffer, the first character pointed to by [data](#data)() can
be accessed, and should be the nul character (`'\0'`).

**Changed in 2.0:**  Added `empty()` and deprecated `is_empty()`.

**Changed in 3.0:**  Removed `is_empty()`.

**See also** [size](#size)(), [clear](#clear)()

------

<a name="end"></a>
### ST::buffer::end

| Signature |   |
|-----------|---|
| <tt>[iterator](#public-types) end() **noexcept**</tt> | (1) |
| <tt>[const_iterator](#public-types) end() **const** **noexcept**</tt> | (2) |
| <tt>[const_iterator](#public-types) cend() **const** **noexcept**</tt> | (3) |

Return an iterator to the end of the buffer.

**Since** string_theory 2.0.

**See also** [begin](#begin)()

------

<a name="front"></a>
### ST::buffer::front

| Signature |   |
|-----------|---|
| <tt>[char_T](#template-parameters) &amp;front() **noexcept**</tt> | (1) |
| <tt>**const** [char_T](#template-parameters) &amp;front() **const** **noexcept**</tt> | (2) |

Returns a reference to the first character in the buffer.  If the buffer is
empty, this will be a reference to the terminating nul character.

**Since** string_theory 2.0.

------

<a name="operator_eq"></a>
### ST::buffer::operator=

| Signature |   |
|-----------|---|
| <tt>*buffer*&lt;[char_T](#template-parameters)&gt; &amp;**operator**=(**const** [null_t](#null_t) &amp;) **noexcept**</tt> | (1) |
| <tt>*buffer*&lt;[char_T](#template-parameters)&gt; &amp;**operator**=(**const** *buffer*&lt;[char_T](#template-parameters)&gt; &amp;copy)</tt> | (2) |
| <tt>*buffer*&lt;[char_T](#template-parameters)&gt; &amp;**operator**=(*buffer*&lt;[char_T](#template-parameters)&gt; &amp;&amp;) **noexcept**</tt> | (3) |

1. Assigns an empty buffer to this object.  Equivalent to calling [clear](#clear)().
2. Copy the contents of `copy` into the current buffer object.
3. Move the contents of `move` into the current buffer object.

**See also** [*(constructor)*](#ctor)

------

<a name="operator_cmp"></a>
### ST::buffer comparison operators

| Signature |   |
|-----------|---|
| <tt>**bool** **operator**==(**const** [null_t](#null_t) &amp;) **const** **noexcept**</tt> | (1) |
| <tt>**bool** **operator**==(**const** *buffer*&lt;[char_T](#template-parameters)&gt; &amp;other) **const** **noexcept**</tt> | (2) |
| <tt>**bool** **operator**!=(**const** [null_t](#null_t) &amp;) **const** **noexcept**</tt> | (3) |
| <tt>**bool** **operator**!=(**const** *buffer*&lt;[char_T](#template-parameters)&gt; &amp;other) **const** **noexcept**</tt> | (4) |
| <tt>**bool** **operator**&lt;(**const** *buffer*&lt;[char_T](#template-parameters)&gt; &amp;other) **const** **noexcept**</tt> | (5) |

1. Returns true if this buffer is empty.
2. Returns true if the contents of this buffer are identical to the contents of
   `other`.  This comparison is safe on buffers with embedded nul characters.
3. Returns true if this buffer is not empty.
4. Returns true if the contents of this buffer are different from the contents of
   `other`.  This comparison is safe on buffers with embedded nul characters.
5. Returns true if the contents of this buffer are lexicographically sorted
   before `other`.  This comparison is safe on buffers with embedded nul
   characters.

**Changed in 3.0:**  Added <tt>**operator**&lt;()</tt> overload.

**See also** [operator==](#operator_cmp_nm)(), [operator!=](#operator_cmp_nm)(),
[compare](#compare)()

------

<a name="operator_index"></a>
### ST::buffer::operator\[\]

| Signature |   |
|-----------|---|
| <tt>[char_T](#template-parameters) &amp;**operator**\[\]([size_t](http://en.cppreference.com/w/cpp/types/size_t) index) **noexcept**</tt> | (1) |
| <tt>**const** [char_T](#template-parameters) &amp;**operator**\[\]([size_t](http://en.cppreference.com/w/cpp/types/size_t) index) **const** **noexcept**</tt> | (2) |

Returns a reference to the character at position `index` with NO bounds checking.

**Since** string_theory 2.0.

------

<a name="operator_string_view"></a>
### ST::buffer::operator std::basic_string_view&lt;char_T&gt; [removed]

| Signature |
|-----------|
| ~~<tt>**operator** [std::basic_string_view](http://en.cppreference.com/w/cpp/string/basic_string_view)&lt;[char_T](#template-parameters)&gt;() **const**</tt>~~ |

This operator overload allows implicit conversion of a `ST::buffer` to a
[std::string_view](http://en.cppreference.com/w/cpp/string/basic_string_view) into
the entire contents of the buffer.

**Since** string_theory 2.0.

**Removed in** string_theory 3.0.

------

<a name="rbegin"></a>
### ST::buffer::rbegin

| Signature |   |
|-----------|---|
| <tt>[reverse_iterator](#public-types) rbegin() **noexcept**</tt> | (1) |
| <tt>[const_reverse_iterator](#public-types) rbegin() **const** **noexcept**</tt> | (2) |
| <tt>[const_reverse_iterator](#public-types) crbegin() **const** **noexcept**</tt> | (3) |

Return a reverse iterator to the reverse-start of the buffer.

**Since** string_theory 2.0.

**See also** [rend](#rend)()

------

<a name="rend"></a>
### ST::buffer::rend

| Signature |   |
|-----------|---|
| <tt>[reverse_iterator](#public-types) rend() **noexcept**</tt> | (1) |
| <tt>[const_reverse_iterator](#public-types) rend() **const** **noexcept**</tt> | (2) |
| <tt>[const_reverse_iterator](#public-types) crend() **const** **noexcept**</tt> | (3) |

Return a reverse iterator to the reverse-end of the buffer.

**Since** string_theory 2.0.

**See also** [rbegin](#rbegin)()

------

<a name="size"></a>
### ST::buffer::size

| Signature |
|-----------|
| <tt>[size_t](http://en.cppreference.com/w/cpp/types/size_t) size() **const** **noexcept**</tt> |

Returns the number of `char_T` character units stored in the buffer, not
including the terminating nul (`'\0'`) character.

------

<a name="strlen"></a>
### ST::buffer::strlen [static]

| Signature |
|-----------|
| <tt>**static** [size_t](http://en.cppreference.com/w/cpp/types/size_t) strlen(**const** [char_T](#template-parameters) \*buffer)</tt> |

Returns the number of characters up to but not including the first
nul-terminator pointed to by `buffer`.  This is equivalent to the C standard
function `strlen()`, except that it works on arbitrary character types.

------

<a name="to_std_string"></a>
### ST::buffer::to_std_string

| Signature |
|-----------|
| <tt>[std::basic_string](http://en.cppreference.com/w/cpp/string/basic_string)&lt;[char_T](#template-parameters)&gt; to_std_string() **const**</tt> |

Convert this buffer to a [std::basic_string](http://en.cppreference.com/w/cpp/string/basic_string)
type compatible with the buffer's `char_T` character type.  Note that this
conversion uses the buffer as-is; that is, it does no encoding or conversion on
the buffer data.

**Since** string_theory 2.0.

------

<a name="view"></a>
### ST::buffer::view

| Signature |
|-----------|
| <tt>[std::basic_string_view](http://en.cppreference.com/w/cpp/string/basic_string_view)&lt;[char_T](#template-parameters)&gt; view([size_t](http://en.cppreference.com/w/cpp/types/size_t) start = 0, [size_t](http://en.cppreference.com/w/cpp/types/size_t) length = [ST_AUTO_SIZE](#ST_AUTO_SIZE)) **const**</tt> |

Return a [std::basic_string_view](http://en.cppreference.com/w/cpp/string/basic_string_view)
into the buffer's character data.

**Since** string_theory 2.0.

------


## Related Non-Member Documentation

<a name="null_t"></a>
### struct ST::null_t
~~~c++
namespace ST
{
    struct null_t { };
    extern const null_t null;
}
~~~

This is a special type designed to provide a clean and efficient way to
construct (or default) empty strings and buffers.  Using it is equivalent
to using the default constructor, but may be shorter to type or more clear
in some situations.  Note that for [ST::string](ST%3A%3Astring) objects,
defaulting to `ST::null` or `ST::string{}` will often produce a faster
construction than defaulting to `""`.

**Examples**
~~~c++
// The following two declarations are equivalent:
ST::string foo = ST::null;
ST::string foo;

void bar(const ST::string &s = ST::null);
~~~

------

<a name="operator_cmp_nm"></a>
### Non-member comparison operators for ST::buffer

| Signature |   |
|-----------|---|
| <tt>**bool** **operator**==(**const** [null_t](#null_t) &amp;, **const** *ST::buffer*&lt;[char_T](#template-parameters)&gt; &amp;right) **noexcept**</tt> | (1) |
| <tt>**bool** **operator**!=(**const** [null_t](#null_t) &amp;, **const** *ST::buffer*&lt;[char_T](#template-parameters)&gt; &amp;right) **noexcept**</tt> | (2) |

1. Returns true if `right` is empty.
2. Returns true if `right` is not empty.

**See also** [operator==](#operator_cmp)(), [operator!=](#operator_cmp)()

------

<a name="operator_stbuf"></a>
### ST::literals::operator"" _stbuf

~~~c++
using namespace ST::literals;
~~~

| Signature |   |
|-----------|---|
| <tt>*ST::char_buffer* **operator**"" _stbuf(**const char** \*str, [size_t](http://en.cppreference.com/w/cpp/types/size_t) size)</tt> | (1) |
| <tt>*ST::wchar_buffer* **operator**"" _stbuf(**const wchar_t** \*str, [size_t](http://en.cppreference.com/w/cpp/types/size_t) size)</tt> | (2) |
| <tt>*ST::utf16_buffer* **operator**"" _stbuf(**const char16_t** \*str, [size_t](http://en.cppreference.com/w/cpp/types/size_t) size)</tt> | (3) |
| <tt>*ST::utf32_buffer* **operator**"" _stbuf(**const char32_t** \*str, [size_t](http://en.cppreference.com/w/cpp/types/size_t) size)</tt> | (4) |
| <tt>*ST::char_buffer* **operator**"" _stbuf(**const char8_t** \*str, [size_t](http://en.cppreference.com/w/cpp/types/size_t) size)</tt> | (5) |

User-defined literal operator to convert string literals to `ST::buffer<T>`
objects efficiently.

**Since:** string_theory 2.3.

**Changed in 3.0:** Moved these to the `ST::literals` namespace to avoid
polluting the global namespace.

**See also** [ST_CHAR_LITERAL](#ST_CHAR_LITERAL)(), [ST_UTF16_LITERAL](#ST_UTF16_LITERAL)(),
[ST_UTF32_LITERAL](#ST_UTF32_LITERAL)(), [ST_WCHAR_LITERAL](#ST_WCHAR_LITERAL)()

------


## Macro Documentation

<a name="ST_AUTO_SIZE"></a>
### ST_AUTO_SIZE
~~~c++
#define ST_AUTO_SIZE (static_cast<size_t>(-1))
~~~

This value is used specially by a variety of string_theory functions to
indicate that a size should be determined automatically instead of by the
caller.

For example, when passing arguments to functions that take a C-style
string, the `ST_AUTO_SIZE` parameter will instruct the function to
determine the length of the string with `::strlen` or equivalent.  For
functions that take a range of characters, this may indicate to use the
remainder of the string after the specified start point rather than the
requiring the caller to determine the length.

------

<a name="ST_CHAR_LITERAL"></a>
### ST_CHAR_LITERAL(str)
~~~c++
#define ST_CHAR_LITERAL(str)  ...
~~~

Construct a `ST::char_literal` from static string data in an efficient manner.

**Since** string_theory 2.3.

**See also** [operator"" _stbuf](#operator_stbuf)()

------

<a name="ST_UTF16_LITERAL"></a>
### ST_UTF16_LITERAL(str)
~~~c++
#define ST_UTF16_LITERAL(str)  ...
~~~

Construct a `ST::utf16_literal` from static string data in an efficient manner.

**Since** string_theory 2.3.

**See also** [operator"" _stbuf](#operator_stbuf)()

------

<a name="ST_UTF32_LITERAL"></a>
### ST_UTF32_LITERAL(str)
~~~c++
#define ST_UTF32_LITERAL(str)  ...
~~~

Construct a `ST::utf32_literal` from static string data in an efficient manner.

**Since** string_theory 2.3.

**See also** [operator"" _stbuf](#operator_stbuf)()

------

<a name="ST_WCHAR_LITERAL"></a>
### ST_WCHAR_LITERAL(str)
~~~c++
#define ST_WCHAR_LITERAL(str)  ...
~~~

Construct a `ST::wchar_literal` from static string data in an efficient manner.

**Since** string_theory 2.3.

**See also** [operator"" _stbuf](#operator_stbuf)()
