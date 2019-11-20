# string_theory iostream support

## Headers
~~~c++
#include <string_theory/iostream>
~~~

## Public Functions

| Name | Summary |
|------|---------|
| [ST::writef](#writef) | Write formatted output to a `std::basic_ostream`-derived streams |
| [operator&lt;&lt;](#operator_shl) | Support writing `ST::string` objects to `std::basic_ostream`-derived streams |
| [operator&gt;&gt;](#operator_shr) | Support reading `ST::string` objects from `std::basic_istream`-derived streams |


## Function Documentation

<a name="writef"></a>
### ST::writef

| Signature |
|-----------|
| ~~<tt>**template** &lt;**class** char_T, **class** traits_T, **typename**... args_T&gt;</tt><br /><tt>**void** ST::writef([std::basic_ostream](http://en.cppreference.com/w/cpp/io/basic_ostream)&lt;char_T, traits_T&gt; &amp;stream, **const char** \*fmt_str, args_T ...args)</tt>~~<br /><tt>**template** &lt;**class** char_T, **class** traits_T, **typename**... args_T&gt;</tt><br /><tt>**void** ST::writef([std::basic_ostream](http://en.cppreference.com/w/cpp/io/basic_ostream)&lt;char_T, traits_T&gt; &amp;stream, **const char** \*fmt_str, args_T &&...args)</tt> |

Writes formatted text to the stream using string_theory formatters.

**Since** string_theory 2.0.

**Changed in 3.0:**  The arguments in `args` are now forwarded to reduce copying.

------

<a name="operator_shl"></a>
### operator&lt;&lt;

| Signature |
|-----------|
| <tt>**template** &lt;**class** char_T, **class** traits_T&gt;</tt><br /><tt>[std::basic_ostream](http://en.cppreference.com/w/cpp/io/basic_ostream)&lt;char_T, traits_T&gt; &amp;**operator**&lt;&lt;([std::basic_ostream](http://en.cppreference.com/w/cpp/io/basic_ostream)&lt;char_T, traits_T&gt; &amp;stream, **const** [ST::string](ST%3A%3Astring) &amp;str)</tt> |

Write an [ST::string](ST%3A%3Astring) to the `stream`, using the same output rules as
an appropriately converted [std::basic_string](http://en.cppreference.com/w/cpp/string/basic_string)
representation of the string data.

**Since** string_theory 2.0.

------

<a name="operator_shr"></a>
### operator&gt;&gt;

| Signature |
|-----------|
| <tt>**template** &lt;**class** char_T, **class** traits_T&gt;</tt><br /><tt>[std::basic_istream](http://en.cppreference.com/w/cpp/io/basic_istream)&lt;char_T, traits_T&gt; &amp;**operator**&gt;&gt;([std::basic_istream](http://en.cppreference.com/w/cpp/io/basic_istream)&lt;char_T, traits_T&gt; &amp;stream, [ST::string](ST%3A%3Astring) &amp;str)</tt> |

Read an [ST::string](ST%3A%3Astring) from the `stream`, using the same input rules as
a [std::basic_string](http://en.cppreference.com/w/cpp/string/basic_string) appropriately
converted to a `ST::string`.

**Since** string_theory 2.0.