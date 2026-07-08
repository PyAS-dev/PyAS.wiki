| Description | Command |
|----|----|
| ApplyMatrix(M, P) | Transforms a matrix using a point |
| det(M) | Computes the determinant of a matrix. Note that for $`2 \times 2`$ and $`3 \times 3`$ matrices it uses hardcoded formulas. For larger matrices it uses the Bareiss algorithm |
| dim(M) | Gives the size of a matrix as a tuple of the form $`(n,\ m)`$ where $`n`$ is the number of columns and $`m`$ is the number of rows |
| I(n) | Creates the $`n \times n`$ identity matrix |
| inv(M) | Computes the inverse of a matrix, denoted $`M^{- 1}`$. If the determinant is 0 (singular matrix), it will raise an error as singular matrices have no inverses |
| InverseFunction(f) | Computes the inverse function of a given function |
| rank(M) | Returns the rank of a matrix |
| PerpendicularVector(v) | Computes the perpendicular vector to for a known vector |
| rref(M) | Computes the reduced row-echelon form of a matrix |
| T(M) | Computes the transpose of a matrix, denoted $`M^{T}`$which is flipping the rows into columns and vice verse |
| UnitPerpendicularVector(a, b) | Computes the unit vector that’s also perpendicular to a vector $`\lbrack a,\ b\rbrack`$ |
| UnitVector(x, y) | Computes the unit vector for a vector $`\lbrack x,\ y\rbrack`$. Note that if the vector is the zero vector $`\overrightarrow{0}`$, it will indicate that the zero vector has no direction |
| vector(x, y) | Creates a vector $`\lbrack x,\ y\rbrack`$ |