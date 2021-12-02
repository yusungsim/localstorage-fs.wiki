Constructor `fsPointer`
=====

Constructor for the **File Pointer** or **Directory Pointer** objects.

Parameter
----

`id` : **Integer**
* A file array index

Returns
---

**File Pointer**, if `id` corresponds to a **File Object**.

**Directory Pointer**, if `id` corresponds to a **Directory Object**.

**Error Pointer**, otherwise.

Note
----

* This constructor needs the file array index `id`, which is unsafe to directly access.
  For safer access, it is not recommended to use `fsPointer` constructor out of the library.