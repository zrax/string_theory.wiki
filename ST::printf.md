# ST::printf

## Headers
~~~c++
#include <string_theory/stdio>
~~~

## Public Functions

| Name | Summary |
|------|---------|
| [ST::printf](#printf) | Write formatted output to `stdout` or a C-style `FILE *` object |


## Function Documentation

<a name="printf"></a>
### ST::printf

| Signature |   |
|-----------|---|
| ~~<tt>**template** &lt;**typename**... args_T&gt;</tt><br /><tt>**void** ST::printf(**const char** \*fmt_str, args_T ...args)</tt>~~<br /><tt>**template** &lt;**typename**... args_T&gt;</tt><br /><tt>**void** ST::printf(**const char** \*fmt_str, args_T &&...args)</tt> | (1) |
| ~~<tt>**template** &lt;**typename**... args_T&gt;</tt><br /><tt>**void** ST::printf([FILE](http://en.cppreference.com/w/cpp/io/c) \*out_file, **const char** \*fmt_str, args_T ...args)</tt>~~<br /><tt>**template** &lt;**typename**... args_T&gt;</tt><br /><tt>**void** ST::printf([FILE](http://en.cppreference.com/w/cpp/io/c) \*out_file, **const char** \*fmt_str, args_T &&...args)</tt> | (2) |

1. Writes formatted text to the C `stdout` stream.
2. Writes formatted text to the C `FILE` stream `out_file`.

These both use the formatting rules defined in the
[Format String Reference guide](Format-String-Reference), rather than classic
C-style printf formatting.

**Changed in 3.0:**  The arguments in `args` are now forwarded to reduce copying.
