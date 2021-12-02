Object **Directory Object**
====

An object indicating the directory in the file entry array.

The files and subdirectories can be accessed by the `children` field, which is an array of file indices for corresponding file entries.

Fields
---

`type` : **string* with the value `"directory"`
* Access `type` field to check if this object is a directory object.

`name` : **string**
* Corresponds to the directory name.

`parent` : **integer**
* A file array index, which is parent directory of this file
* Note : The root directory's `parent` is itself. (index `0`)

`children` : **Array**
* An array of file array indices, corresponding to file entries of children files and subdirectories.

`data` : **Object**
* An object with arbitrary information stored with the directory.
