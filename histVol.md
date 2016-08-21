### Function

---

Parameters: Time (type **array**), Returns (type **array**), n-days (type **number**)

Returns: Time (type **array**), Volatility (type **array**), AccumulatedVolatility (type **array**), Error (type **number**)

---

Calculates the historical [volatility](https://en.wikipedia.org/wiki/Volatility_(finance)) according to `Equation 3` for the price _Returns_ input and the accumulated volatility according to `Equation 4`. Error will return 1 if `n` is not a number or it exceeds the length of _Returns_ and 0 otherwise. If `n` is not supplied, it defaults to 10.

#### Equation 3
![equation](https://github.com/joaocarmo/market-reconstruction/blob/master/images/eq3.png)

Where T is the time period determined by the _n_-days parameter to use in order to calculate the corresponding volatility. This is most commonly known as the [standard deviation](https://en.wikipedia.org/wiki/Standard_deviation) for the [average](https://en.wikipedia.org/wiki/Arithmetic_mean) [rate of return](https://en.wikipedia.org/wiki/Rate_of_return).

#### Equation 4
![equation](https://github.com/joaocarmo/market-reconstruction/blob/master/images/eq4.png)