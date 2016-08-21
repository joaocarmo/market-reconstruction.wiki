### Function

---

Parameters: Time (type **array**), DetrendedPrices (type **array**), n-thDegreeFit (type **number**)

Returns: Time (type **array**), Prices (type **array**), Error (type **number**)

---

Takes the raw data from the source (time and price) and finds the best `nth-polynomial` fit, then it uses that to detrend and rescale the data using `Equation 1`. If _n_ is not supplied as a parameter, then it defaults to 7.

#### Equation 1
![equation](https://github.com/joaocarmo/market-reconstruction/blob/master/images/eq1.png)

Where x(t) is the rescaled price, p(t) is the original price, q(t) is the polynomial fit and \<p(t)\> is the average of p(t).