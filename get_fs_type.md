Function `get_fs_type`
====

Return the type of the object at the index.

Possible types are `"file"`, `"directory"`, and `"error"`.

Parameter
----

`id` : **Integer**

  * A file array index for the target file/directory object.

Returns
---

**string**

- `"file"` if the index corresponds to a file object,

- `"directory"` if the index corresponds to a directory object,

- `"error"` otherwise.