Function `child_file_pointer`
====

Finds the file inside a directory by a name.

Parameter
----

`fp` : **Directory Pointer**
* A directory pointer object corresponding to target's parent directory.

`name` : **String**
* Filename of target file to find.

Returns
---

**File Pointer**, if given `fp` is a **Directory Pointer** and a target file exists inside the directory.

**Error Pointer**, otherwise.