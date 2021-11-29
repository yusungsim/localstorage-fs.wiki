`fs-pointer.js`
===

Overview
---

Provides a High-level functions to access the localStorage file system, a safe wrappers for `localstorage-fs.js`.

* An access to a file or a directory is represented as _a pointer object_.
  It points to a single file or directory, and provides access/modifier functions with respect to the file or the directory.
* Use `get_root_pointer()` to get the initial pointer to the root directory.
  Then use the provided functions to access the files, subdirectories, modify or delete them,
  and get the pointer to the files, subdirectories, or the parent directory.


Constants
----

`fs_key` : The constant key of localStorage that stores the file object array.



Functions
----

[`check_fs`](../wiki/check_fs) : Check if a localStorage entry for the file system exists and correctly initialized with a root directory.

[[init_fs]] : Initialize the file system, by adding localStorage entry and a root directory.

[[clear_fs]] : Clear out the file system from localStorage.

[[load_fs]] : Load the file object array from localStorage.

[[store_fs]] : Store the given file object array to localStorage.

[[get_new_id]] : Find a new array index for new allocation.

[[new_file]]: Construct a file object.

[[new_directory]]: Construct a directory object.

