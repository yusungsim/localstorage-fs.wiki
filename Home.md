API Overview for `localstorage-fs`
====

Features
---

### Persistently store any JS object in browser localStorage.

Modern browsers support [localStorage API](https://developer.mozilla.org/en-US/docs/Web/API/Window/localStorage),
a set of key-associated data store that persists even after the browser shutdown.
This library utilizes the localStorage API to persistently store any JS object and load it later.
Thus, the stored objects can be recovered after the browser shutdown.
  
### Organizing stored data in terms of files and directory.

The stored JS objects are organized similar to files in common file system.
The library provides functions to manage hierarchical structure of files using directories. Directories store files and subdirectories. 

### Representing directory and file as an abstract pointer, which is implemented as JS object to be used in other JS code.

The library provides pointer-based high-level API to access files and directories.
The API functions allow to read list of files and subdirectories, add a file or a subdirectory,
modify the content of the file, and remove a file or a subdirectory.
For the initial access to the file system, the library provides API function to return the root directory.


Usage
---

The module `fs-pointer` is exported as default upon import. Programmer can use all exported function in `fs-pointer` by import.

```js
// import the module with `require` statement
const fsp = require("@systemop/localstorage-fs");

// every exports in `fs-pointer` module are available.
let root = fsp.get_root_pointer();
let files = fsp.get_file_list(root)
```

Refer to API documentations in the 'Modules' section for detailed explanation.

Modules
----

### [[File system pointer|fs-pointer]]

**High-level functions** to access the localStorage file system

> This is the recommended way to use the localstorage-fs library.

* `fs-pointer.js` provides a _safe wrappers_ for `localstorage-fs.js`.
* An access to a file or a directory is represented as _a pointer object_.
  It points to a single file or directory, and provides access/modifier functions with respect to the file or the directory.
* Use `get_root_pointer()` to get the initial pointer to the root directory.
  Then use the provided functions to access the files, subdirectories, modify or delete them,
  and get the pointer to the files, subdirectories, or the parent directory.

### [[Local storage file system|localstorage-fs]]

**Low-level functions** for organized access to the local storage

* `localstorage-fs.js` provides _index-based low-level functions_ to access the localStorage file system.
* Provides functions to load/store the file array from the localStorage.
* Provides constructors for objects that will be used as file/directory in the file system.
* Provides atomic access functions to the localStorage, getting the file array index and file/directory object as arguments.