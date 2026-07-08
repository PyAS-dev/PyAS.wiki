# Section 1 – Introduction

**What is PyAS?**

PyAS is a computer algebra system written in Python. In order to install
it go to <https://github.com/PyAS-dev/PyAS>. More information can be
found on the official repo in the installation link.

**Prequisites and Dependencies**

- Python 3

- SymPy

- mpmath

Since sympy is not a part of Python’s built-in libraries, you must
install it via the terminal. To install type

`pip install sympy`

into the terminal.

The reason sympy is required is because it is a powerful library for
symbolic computation which allow computers to essentially perform
operations on variables and not just numbers. mpmath may not be need to
installed as downloading sympy will allow mpmath to be downloaded
automatically

# Section 2 – Basics of PyAS

While using PyAS you may find some differences than in normal math,
which this section will address.

Firstly some mathematical constants will change.

Euler’s number $`e`$ is represented by E and the imaginary unit
$`i = \sqrt{- 1}`$ is represented by I. The reason is because e and i
are usually variable names and could be overwritten and because
mathematicians are used to i. Although it isn’t a mathematical constant
infinity is represented as oo as it is easy to type.

Next some operators will change.

Due to python’s limitations you will need to explicitly reference
multiplication in your expressions so you need to write 2\*x instead of
2x. For arguments where you need to enter vectors you can pass them as a
list. For example the vector $`\left\lbrack \begin{array}{r}
1 \\
2 \\
3
\end{array} \right\rbrack`$ is written as `[1, 2, 3]`. In most commands
in the linear algebra module you need to pass matrices which is
represented as `Matrix()` where the entries are a list of lists. So the
matrix $`\begin{bmatrix}
1 & 2 \\
3 & 4
\end{bmatrix}`$ is written as `Matrix([[1, 2\], [3, 4]])`. To call a
command you write your command’s name and then the command’s
arguments inside the parenthesis. So it’s `f(argument1, argument2,…)`.
Where `f` is the command name and each of the arguments could be numbers,
functions, vectors, lists, matrices and other commands.

# Section 3

**Notes**

**Metrics as of PyAS 1.3.10**
| Module | Commands |
|----|----|
| functions | 54 |
| algebra | 33 |
| calculus | 63 |
| linear_algebra | 13 |
| Total | 163 |

All trigonometric functions will assume the argument is in radians

For complex inputs it will return the principal branch

Note that `absolute_value`, `sign`, `arctan2`, `dirac` and `heaviside` assume inputs are
real numbers

For `bezier_curve`, turn the points into vectors like this: `vector(x, y)`