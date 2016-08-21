### Function

Parameters: Time (type **array**), Prices (type **array**), n-days (type **number**)

Returns: Time (type **array**), Returns (type **array**), Error (type **number**)

Calculates the n-day returns for the input _Prices_ and _Time_ according to `Equation 2`.

#### Equation 2
![equation](https://github.com/joaocarmo/market-reconstruction/blob/master/images/eq2.png)

Where r(t,n) are the returns, p(t) are the prices at t and p(t+n) are the prices at t + n days.