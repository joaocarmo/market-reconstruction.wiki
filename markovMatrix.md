### Function

---

Parameters: CodedReturns (type ***array***)

Returns: Markov (type ***array***)

---

This function calculates the Markov probability matrix for the coded data. It detects the Alphabet length by the number of unique elements present in the _CodedReturns_ and constructs the `AxA` probability matrix, where the P( X | Y ) is given the X row and Y column of the Markov matrix, meaning that the probability of X today given Y yesterday is stored in the (X,Y) cell of the matrix.