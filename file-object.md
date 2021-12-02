Object **File Object**
====

An object indicating the file in the file entry array.

Fields
----

`type` : **string** with value `"file"`
* Access `type` field to check if this object is a file objcet.

`name` : **string**
* Corresponds to the file name

`parent` : **Integer**
* A file array index, which is parent directory of this file.

`data` : **Object**
* The actual content of the file object.