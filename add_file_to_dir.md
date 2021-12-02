Function `add_file_to_dir`
====

Add a file under the directory at given index.

Parameter
----

`id` : **Integer**
* A file array index for parent directory.

`new_file` : **File Object**
* A file object to be stored

Returns
----

**Integer**
* A file array index where the new file object is stored.

Note
----

* throws `NotDirectoryError` if an entry at `id` is not a directory.
* automatically assigns a new index for the new file object, using `get_new_id()`.