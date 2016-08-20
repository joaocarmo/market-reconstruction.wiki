### preProcess

Parameters: t (type **vector**), Prc (type **vector**), n (type **number**)

Returns: Time (type **vector**), Prices (type **vector**), err (type **number**)

Takes the raw data from the source (time and price) and finds the best `n-polynomial` fit, then it uses that to trend and rescale the data (eq. 1). If _n_ is not supplied as a parameter, then it defaults to 7.

![equation](http://www.sciweavers.org/tex2img.php?eq=x%28t%29%20%3D%20p%28t%29%20%5Cfrac%7B%3Cp%28t%29%3E%7D%7Bq%28t%29%7D%20&bc=White&fc=Black&im=jpg&fs=12&ff=arev&edit=0)
(eq. 1)