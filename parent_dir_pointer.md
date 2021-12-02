Function `parent_dir_pointer`
====

Returns a directory pointer to the parent directory of the given pointer.

Parameter
---

`fp` : **File Pointer** or **Directory Pointer**

Returns
---

**Directory Pointer**, corresponds to the parent directory of `fp`.

Note
---

The root directory's parent is itself. i.e. the following code succeeds.

```js
const root = get_root_pointer()
assert(parent_dir_pointer(root) == root)
```