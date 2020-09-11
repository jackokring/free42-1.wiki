`QPI` is a display mode (affecting reals only) where the lowest denominator rational approximation with some common wrapper processing is displayed if it will fit on the display line, otherwise, the default display (`FIX`, `ENG`, `SCI` or `ALL` without `QPI`) for that line is shown. `RND` does not use the approximation. It uses the default for the display without `QPI`.

`CFR` accepts a real in Y to convert into a continued fraction. X specifies the number of terms to return. A new matrix of size 1 row by X columns is returned in X, and Y returns the continuation real for further terms if needed.

`CFA` accepts a real matrix and for each row performs a conversion to continually better approximants along the row. Multiple rows allow matrix algebra to be used to build function approximants.