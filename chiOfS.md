### Function

---

Parameters: S (type ***array***), n (type ***array***)

Returns: Chi (type ***array***), q (type ***array***), Error (type ***number***)

---

If we take that the q-order moment of the n-day returns is given by `equation 7`, then we can linearize it using logarithms as `equation 8` in order to find the value of the exponent Chi(q) through a linear regression. This function takes in the moments from `q=i` and returns the _Chi_ and corresponding _q_ in two distinct ordered arrays. If the size of S and n do not match, _err_ is returned with the value of 1 and 0 otherwise.

#### Equation 7
![equation](https://github.com/joaocarmo/market-reconstruction/blob/master/images/eq7.png)

#### Equation 8
![equation](https://github.com/joaocarmo/market-reconstruction/blob/master/images/eq8.png)