### preProcess

Parameters: t (type **vector**), Prc (type **vector**), n (type **number**)

Returns: Time (type **vector**), Prices (type **vector**), err (type **number**)

Takes the raw data from the source (time and price) and finds the best `n-polynomial` fit, then it uses that to trend and rescale the data (eq. 1). If _n_ is not supplied as a parameter, then it defaults to 7.

#### Equation 1
![equation](https://github.com/joaocarmo/market-reconstruction/blob/master/images/eq1.png)