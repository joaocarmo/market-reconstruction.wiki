### Function

---

Parameters: Time (type ***array***), Prices (type ***array***), N (type ***number***), Q (type ***number***)

Returns: S (type ***array***), n (type ***array***), Error (type ***number***)

---

This function calculates the moments of q-order of the n-day returns according to `equation 10`. It returns the moments from q=1 up to q=Q (or 8, if Q is not an input) for all the 1-day, 2-day, ..., N-day returns. If N is larger than the length of _Prices_, then Error is output as 1 and 0 otherwise.

#### Equation 10
![equation](https://github.com/joaocarmo/market-reconstruction/blob/master/images/eq10.png)