### Function

---

Parameters: Time (type **array**), Prices (type **array**), TimeOffset (type **number**), n-days (type **number**)

Returns: Correlations (type **array**), TimeIntervals (type **array**), Error (type **number**)

---

Calculates the correlations of _n_-day returns in a _TimeOffset_ window according to `Equation 5` and `Equation 6`. Error returns 1 if the length of _Time_ and _Prices_ doesn't agree and 0 otherwise. If `n` is not supplied, it defaults to 1.

#### Equation 5

![equation](https://github.com/joaocarmo/market-reconstruction/blob/master/images/eq5.png)

#### Equation 6

![equation](https://github.com/joaocarmo/market-reconstruction/blob/master/images/eq6.png)