API Overview for localStorage-fs
====

Features
---

* **Saving any JS object in browser localStorage, thus recoverable even after the browser shuts down.**

  Modern browsers support [localStorage API](https://developer.mozilla.org/en-US/docs/Web/API/Window/localStorage), a set of key-associated data store that persists even after the shutdown. This library utilizes the localStorage API to persistently store any JS object and load it later.
  
* **Organizing stored data in terms of files and directory.**

  The stored JS objects are organized similar to files in common file system. The library provides functions to manage hierarchical structure of files using directories. Directories store files and subdirectories. 

* **Representing directory and file as an abstract pointer, which is implemented as JS object to be used in other JS code.**

  The library provides pointer-based high-level API to access files and directories. The API functions allow to read list of files and subdirectories, add a file or a subdirectory, modify the content of the file, and remove a file or a subdirectory. For the initial access to the file system, the library provides API function to return the root directory.