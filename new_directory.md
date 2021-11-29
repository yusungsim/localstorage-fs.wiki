Function `new_directory`
====

Construct a directory object.

Parameter
----

`name` : **string**

  * Name for the new directory object.

`parent` : **Integer**

  * A file object array index corresponds to the parent directory of this directory.

`data` : **Object**

  * Any object that contains related information for the directory.
  * ex) `{ createdAt: new Date() }`

Returns
---

**Directory Object**