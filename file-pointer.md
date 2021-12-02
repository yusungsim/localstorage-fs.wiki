Object **File Pointer**
====

Pointer object that represents the file.

The actual file content can be retrieved with `data()` method.

Fields
----

`type` : **String** with the value `"file"`
* Access this field to check if the pointer is a file pointer.

`name` : **String**
* File name

`id` : **Integer**
* The file array index of the file.

Methods
----

`parent()`
* Returns **Directory Pointer** to the parent directory of this file.

`children()`
* Returns an **Error Pointer**.

`files()`
* Returns an **Error Pointer**.

`dirs()`
* Returns an **Error Pointer**.

> Note that file cannot have subdirectories or file inside.

`data()`
* Returns the file content object.