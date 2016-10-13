### Function

---

Parameters: FirstSequence (type ***array***), SecondSequence (type ***array***), K (type ***number***), Alphabet (type ***number***)

Returns: Forecast (type ***array***), RandomForecast (type ***array***), Error (type ***number***)

---

This is analogous to the [procRcnst](/joaocarmo/market-reconstruction/wiki/procRcnst) function, but for K-blocks. If K is not an input, then it defaults to 2 and it behaves exactly as `procRcnst`.