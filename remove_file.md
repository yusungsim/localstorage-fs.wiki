Function `remove_file`
=====

Deletes the file at the given index from given file array, storing result into local storage.

Parameter
---

`id` : **Integer**
* A file array index indicating target file object for deletion.

`temp_ls` : **Array**
* Original array of file system entries.

Returns
----

**Array**
* Resulting array of file system entries, with target file is deleted.

Note
----

* throws `NotFileError` if the entry at `id` is not a file object.