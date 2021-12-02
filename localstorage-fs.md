`localstorage-fs.js`
===

Overview
---

Provide low-level functions for direct access to the local storage file system.


Constants
----

`fs_key` : The constant key of localStorage that stores the file object array.

`NotFileError` : Error object indicates that a given argument is not a file.

`NotDirectoryError` : Error object indicates that a given argument is not a directory.

`NotExistError` : Error object indicates that a file or a directory indicated by a given argument does not exist.

`AlreadyExistError` : Error object indicates that a file or a directory indicated by a given argument already exists.


Object Descriptions
----

[**File Object**](https://github.com/yusungsim/localstorage-fs/wiki/file-object)
: An object indicating a file.

[**Directory Object**](https://github.com/yusungsim/localstorage-fs/wiki/dir-object)
: An object indicating a directory.

**Error Object** : An object indicating an file system access error.
* It has only one field, `type` which value is `"error"`.

Functions
----

[`check_fs`](https://github.com/yusungsim/localstorage-fs/wiki/check_fs)
: Check if a localStorage entry for the file system exists and correctly initialized with a root directory.

[`init_fs`](https://github.com/yusungsim/localstorage-fs/wiki/init_fs)
: Initialize the file system, by adding localStorage entry and a root directory.

[`clear_fs`](https://github.com/yusungsim/localstorage-fs/wiki/clear_fs)
: Clear out the file system from localStorage.

[`load_fs`](https://github.com/yusungsim/localstorage-fs/wiki/load_fs)
: Load the file object array from localStorage.

[`store_fs`](https://github.com/yusungsim/localstorage-fs/wiki/store_fs)
: Store the given file object array to localStorage.

[`get_new_id`](https://github.com/yusungsim/localstorage-fs/wiki/get_new_id)
: Find a new array index for new allocation.

[`new_file`](https://github.com/yusungsim/localstorage-fs/wiki/new_file)
: Construct a file object.

[`new_directory`](https://github.com/yusungsim/localstorage-fs/wiki/new_directory)
: Construct a directory object.

[`get_fs_type`](https://github.com/yusungsim/localstorage-fs/wiki/get_fs_type)
: Return the type of the object at the index.

[`read_file`](https://github.com/yusungsim/localstorage-fs/wiki/read_file)
: Return the file object at the index.

[`read_directory`](https://github.com/yusungsim/localstorage-fs/wiki/read_directory)
: Return the directory object at the index.

[`write_file`](https://github.com/yusungsim/localstorage-fs/wiki/write_file)
: Store the file object at the index.

[`write_file_data`](https://github.com/yusungsim/localstorage-fs/wiki/write_file_data)
: Change content data of the file object at the index.

[`write_directory`](https://github.com/yusungsim/localstorage-fs/wiki/write_directory)
: Store the directory object at the index.

[`add_file_to_dir`](https://github.com/yusungsim/localstorage-fs/wiki/add_file_to_dir)
: Store the new file object under the directory given by the index.

[`add_dir_to_dir`](https://github.com/yusungsim/localstorage-fs/wiki/add_dir_to_dir)
: Store the new directory object under the directory given by the index.

[`remove_file`](https://github.com/yusungsim/localstorage-fs/wiki/remove_file)
: Remove the file object at the index.

[`remove_directory`](https://github.com/yusungsim/localstorage-fs/wiki/remove_directory)
: Remove the directory object at the index.