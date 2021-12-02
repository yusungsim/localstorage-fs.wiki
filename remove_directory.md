Function `remove_directory`
=====

Deletes a directory at given index from the file array, storing the resulting array at the local storage.

Parameter
---

`id` : **Integer**
* A file array index for target directory for deletion.

`temp_ls`: **Array**
* Original array of file system entries.

Returns
---

**Array**
* Resulting array of file system entries, after deleting the target directory.

Note
----

* throws `NotDirectoryError` if entry at `id` is not a directory object.