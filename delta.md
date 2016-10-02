### Function

---

Parameters: Time (type ***array***), Prices (type ***array***), N (type ***number***)

Returns: Delta (type ***array***), n (type ***array***)

---

For a given limit of n-day returns _N_, the function returns the deltas according to `equation 9` for 1-day, 2-day, ..., up to N-day returns.

#### Equation 9
![equation](https://github.com/joaocarmo/market-reconstruction/blob/master/images/eq9.png)