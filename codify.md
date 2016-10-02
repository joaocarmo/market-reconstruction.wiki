### Function

---

Parameters: Returns (type ***array***), Alphabet (type ***number***)

Returns: CodedReturns (type ***array***), Error (type ***number***)

---

This is one of the most important functions. If the _Alphabet_ length is not set, it defaults to `3` and it must always be an _odd_ integer greater than 2. Also, _Returns_ must be a floating point type array in order for _Error_ to return 0, otherwise it will be set to 1. It takes in the _Returns_ and outputs them in a coded array with an _Alphabet_ number of distinct symbols.

#### Example

If _Alphabet_ is set to 5, then 3 means that on that particular day the stock price stayed within 1 standard deviation from the mean. If the price varied more than 1 standard deviation, then it would be coded as 2/4 or 1/5 if it went lower/higher than 2 standard deviations from the mean.