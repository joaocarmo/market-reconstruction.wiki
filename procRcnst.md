### Function

---

Parameters: Markov (type ***array***), OriginalPrices (type ***array***), Alphabet (type ***number***)

Returns: ForecastedPrices (type ***array***), RandomForecast (type ***array***), Error (type ***number***)

---

This is one of the most important functions. It takes in the _OriginalPrices_ vector coded with the [codify](/joaocarmo/market-reconstruction/wiki/codify) function and uses it together with the _Markov_ probability matrix computed with the [markovMatrix](/joaocarmo/market-reconstruction/wiki/markovMatrix) function. It outputs a new array of _ForecastedPrices_. The Markov matrix must be a square `NxN` matrix and the function needs exactly 2 arguments to execute, otherwise _Error_ will return 1.

If the _Alphabet_ argument is omitted, then the function infers the alphabet from the sequence. It's thus an optional argument to supply, but should save some computing time.

#### How it works

In a nutshell, the function reads one value Y at a time from the _OriginalPrices_ and then finds all the probabilities associated with Y from the accumulated Markov matrix. That is, P( X | Y ) probability of X happening given that Y has occurred. Then, it throws a random number in the range [0-1] to determine X through P( X | Y ).

At the same time, this function also computes a random forecast by using the uniform distribution of `1 / Alphabet` for each forecasted value instead of the empirical probability given by the Markov matrix.