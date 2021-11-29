`fs-pointer.js`
===

Overview
---

Provide high-level safe wrappers for access to the local storage file system.


Object Constructors
----

[`fsPointer`](https://github.com/yusungsim/localstorage-fs/wiki/fspointer)
: Returns a pointer-like object that wraps a file or directory at the given index.


Functions
----

[`get_root_pointer`](https://github.com/yusungsim/localstorage-fs/wiki/get_root_pointer)
: Returns a pointer to the root directory.

[`error_pointer`](https://github.com/yusungsim/localstorage-fs/wiki/error_pointer)
: Returns a pointer the represents erroneous access.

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