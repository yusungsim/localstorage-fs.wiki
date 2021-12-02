Function `child_dir_pointer`
====

Finds the dir inside a directory by a name.

Parameter
----

`fp` : **Directory Pointer**
* A directory pointer object corresponding to target's parent directory.

`name` : **String**
* Directory name of target directory to find.

Returns
---

**Directory Pointer**, if given `fp` is a **Directory Pointer** and a target directory exists inside the parent directory.

**Error Pointer**, otherwise.