Function `add_file_to_pointer`
====

Adds a file inside the directory given by the argument.

Parameter
----

`fp` : **Directory Pointer**
* A pointer to parent directory for the new file to be inside.

`filename`: **String**
* New filename

`filedata`: **Object**
* Object correspond to the file content

Returns
----

**File Pointer**, corresponding to the newly added file, if the given `fp` is a directory pointer.

**Error Pointer**, otherwise.