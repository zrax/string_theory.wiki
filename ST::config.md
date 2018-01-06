# string_theory configuration macros and types

## Macros

| Name | Summary |
|------|---------|
| [ST_MAJOR_VERSION](#ST_MAJOR_VERSION) | Major string_theory version |
| [ST_MINOR_VERSION](#ST_MINOR_VERSION) | Minor string_theory version |
| [ST_VERSION](#ST_VERSION) | Complete string_theory version (numeric) |
| [ST_VERSION_STR](#ST_VERSION_STR) | Complete string_theory version as a string literal |

## Public Types

| Type | Definition |
|------|------------|
| `ST_ssize_t` | <tt>ssize_t</tt> -- provided for platforms that don't define `ssize_t` |

## Macro Documentation

<a name="ST_MAJOR_VERSION"></a>
### ST_MAJOR_VERSION
~~~c++
#define ST_MAJOR_VERSION ...
~~~

String theory major version.  For example, in string_theory 2.1, this value would be `2`.

------

<a name="ST_MINOR_VERSION"></a>
### ST_MINOR_VERSION
~~~c++
#define ST_MINOR_VERSION ...
~~~

String theory minor version.  For example, in string_theory 2.1, this value would be `1`.

------

<a name="ST_VERSION"></a>
### ST_VERSION
~~~c++
#define ST_VERSION ((ST_MAJOR_VERSION * 100) + ST_MINOR_VERSION)
~~~

Complete string_theory API version as a numeric value.  For example,
in string_theory 2.1, this value would be `201`.

------

<a name="ST_VERSION_STR"></a>
### ST_VERSION_STR
~~~c++
#define ST_VERSION_STR ...
~~~

Complete string_theory API version as a string literal.  For example,
in string_theory 2.1, this value would be `"2.1"`.