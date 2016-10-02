### Function

---

Parameters: Maximum (type ***number***), Length (type ***number***)

Returns: RandomVector (type ***array***)

---

It tries to fetch a vector of a certain _Length_ from [random.org](http://www.random.org) using the function `trueRand` containing random integers ranging from 1 to _Maximum_. If it fails, then it generates the same using MATLAB's PRNG (pseudorandom number generator).