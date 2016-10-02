### Function

---

Parameters: Markov (type ***array***)

Returns: AccMarkov (type ***array***)

---

It converts a Markov probability matrix into an accumulated probability matrix of the same kind.

### Example

If the Markov probability matrix is
```
    0.0435    0.0092    0.0471
    0.8406    0.9801    0.8941
    0.1159    0.0107    0.0588
```

Then the accumulated Markov probability matrix is
```
    0.0435    0.0092    0.0471
    0.8841    0.9893    0.9412
    1.0000    1.0000    1.0000
```