`fs-pointer.js`
===

Overview
---

Provide high-level safe wrappers for access to the local storage file system.

Object Descriptions
----

[**File Pointer**](https://github.com/yusungsim/localstorage-fs/wiki/file-pointer)
: Pointer object indicating a file.

[**Directory Pointer**](https://github.com/yusungsim/localstorage-fs/wiki/dir-pointer)
: Pointer object indicating a directory.

**Error Pointer** : Pointer object indicates a erroneous result. Only has a field `type : "error` and `msg` indicating the error message.

Object Constructors
----

[`fsPointer`](https://github.com/yusungsim/localstorage-fs/wiki/fspointer)
: Returns a pointer-like object that wraps a file or directory at the given index.


Functions
----

[`get_root_pointer`](https://github.com/yusungsim/localstorage-fs/wiki/get_root_pointer)
: Returns a pointer to the root directory.

[`get_file_list`](https://github.com/yusungsim/localstorage-fs/wiki/get_file_list)
: Returns an array of file objects reside under the directory given by the pointer.

[`get_dir_list`](https://github.com/yusungsim/localstorage-fs/wiki/get_dir_list)
: Returns an array of subdirectory objects reside under the directory given by the pointer.

[`child_file_pointer`](https://github.com/yusungsim/localstorage-fs/wiki/child_file_pointer)
: Returns the pointer of file under the directory with given name.

[`child_dir_pointer`](https://github.com/yusungsim/localstorage-fs/wiki/child_dir_pointer)
: Returns the pointer of subdirectory under the directory with given name.

[`parent_dir_pointer`](https://github.com/yusungsim/localstorage-fs/wiki/parent_dir_pointer)
: Returns the pointer of parent directory for the given directory pointer.

[`add_file_to_pointer`](https://github.com/yusungsim/localstorage-fs/wiki/add_file_to_pointer)
: Adds the file under the directory given by the pointer.

[`add_dir_to_pointer`](https://github.com/yusungsim/localstorage-fs/wiki/add_dir_to_pointer)
: Adds the subdirectory under the directory given by the pointer.

[`remove_pointer`](https://github.com/yusungsim/localstorage-fs/wiki/remove_pointer)
: Remove the file or directory given by the pointer.

[`update_data_file_pointer`](https://github.com/yusungsim/localstorage-fs/wiki/update_data_file_pointer)
: Change the file content of the file given by the pointer.

[`get_path_pointer`](https://github.com/yusungsim/localstorage-fs/wiki/get_path_pointer)
: Returns the pointer to the given path. Supports both absolute and relative path.

[`get_pointer_path`](https://github.com/yusungsim/localstorage-fs/wiki/get_pointer_path)
: Returns the path string that represents the given pointer.


