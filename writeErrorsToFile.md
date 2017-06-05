### Function

---

Parameters: WriteFolder (type **string**), Axis (type **array**), Errors (type **array**), Random (type **array**)

Returns: Error (type **number**)

---

Writes the output of the errors from [calcBlockErrors](https://github.com/joaocarmo/market-reconstruction/wiki/calcBlockErrors) to a text file. It writes the axis array on the first line, the errors on the second line and the random forecast on the third line.

Filename will be `errors_05-06-2017_21-40-23.txt`.