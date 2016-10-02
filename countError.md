### Function

---

Parameters: OriginalPrice (type ***array***), ForescastedPrice (type ***array***)

Returns: ErrorCount (type ***array***)

---

It counts how many elements of the _ForescastedPrice_ are off from the _OriginalPrice_ and how far off they are. The output is a `Ax2` matrix where A is the alphabet length and it contains the error and the number of elements that are off by that amount per row.