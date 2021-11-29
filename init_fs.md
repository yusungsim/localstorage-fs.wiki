Function `init_fs`
===

Initialize the file system, by adding localStorage entry and a root directory.


Parameters
---

None


Returns
---

None


Note
---

By `init_fs`, the root directory is stored in the index 0. Other functions assume that the root directory resides in the index 0. Unexpected error can occur if the file system is not initialized with `init_fs`.