Function `add_dir_to_pointer`
====

Adds a directory inside the directory given by the argument.

Parameter
----

`fp` : **Directory Pointer**
* A pointer to parent directory for the new directory to be inside.

`dirname`: **String**
* New directory name

`dirdata`: **Object**
* Object correspond to the arbitrary directory information

Returns
----

**Directory Pointer**, corresponding to the newly added directory, if the given `fp` is a directory pointer.

**Error Pointer**, otherwise.