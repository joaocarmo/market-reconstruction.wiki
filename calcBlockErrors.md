### Function

---

Parameters: ForecastArray (type ***array***), OriginalPrices (type ***array***), Method (type ***number***)

Returns: ErrorCount (type ***array***)

---

This is **not** analogous to the [countError](/joaocarmo/market-reconstruction/wiki/countError) function and is meant to be used specifically with the K-block functions. If the method is not an input, then it defaults to `Method 1`. It takes each forecast from the _ForecastArray_ and compares it with the _OriginalPrices_ using one of the methods.

#### Method 1
Accumulates the absolute magnitude differences between the values in the forecast and the original sequence.

#### Method 2
Similar to `Method 1`, but it only accumulates 1 per error regardless of its magnitude.

#### Method 3
Similar to `Method 1`, but it sums the square of the difference and the result is finally square rooted.