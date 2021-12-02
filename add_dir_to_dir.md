Function `add_dir_to_dir`
====

Adds a directory under the directory at given index.

Parameter
-----

`id` : **Integer**
* A file array index indicating the parent directory for a new directory.

`new_dir` : **Directory Object**
* New directory object to be stored.

Returns
-----

**Integer**
* A file array index where the new directory object is stored.

Note
----

* throws `NotDirectoryError` if entry at `id` is not a directory.
* automatically assigns a new array index for the new directory using `get_new_id()`.