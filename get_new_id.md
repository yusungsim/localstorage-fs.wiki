Function `get_new_id`
=====

Find a new array index for new allocation.

First tries to find an empty cell (`undefined`).
If an empty cell is found, return the index.
Otherwise, return the length of the file object array,
so that a new file object can be appended at the end of the array.

Parameter
---

None

Returns
---

**Integer**, corresponds to the new array index.

  * 0 <= (returned index) <= (current length of the file object array)