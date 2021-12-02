Function `get_path_pointer`
=====

Parse the given path string to the file pointer or directory pointer.

Path string is a `"/"`-separated sequence of names.

Supports both relative and absolute path.

Examples

```
"/a/b/c/d" : absolute path, Root -> Dir "a" -> Dir "b" -> Dir "c" -> (Dir or File) "d"
"a/b/c/d" : relative path, (Dir for fp) -> Dir "a" -> Dir "b" -> Dir "c" -> (Dir or File) "d"
```

Parameter
----

`fp` : **Directory pointer**
* a start pointer for the relative path search.

`path` : **String**
* The path string.

Returns
-----

**File Pointer**, if the path is valid and corresponds to the file.

**Directory Pointer**, if the path is valid and corresponds to the directory.

**Error Pointer**, otherwise.