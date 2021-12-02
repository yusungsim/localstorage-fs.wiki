Object **Directory Pointer**
====

Pointer object that represents the directory.

Subdirectories and the files inside can be retrieved by `dire()` and `files()` method.

Fields
----

`type` : **String** with the value `"directory"`
* Access this field to check if the pointer is a directory pointer.

`name` : **String**
* Directory name

`id` : **Integer**
* The file array index of the directory.

Methods
----

`parent()`
* Returns **Directory Pointer** to the parent directory of this directory.

`children()`
* Returns an **Array** of **File Pointers** and **Directory Pointers** that is inside of this directory.

`files()`
* Returns an **Array** of **File Pointers** that is inside of this directory.

`dirs()`
* Returns an **Array** of **Directory Pointers** that is inside of this directory.

`data()`
* Returns the arbitrary information object of this directory.