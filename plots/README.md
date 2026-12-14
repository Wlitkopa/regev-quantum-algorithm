# Effectiveness plots

Effectiveness of the implementation of Regev's algorithm with the Gaussian (Grover--Rudolph) initialization of the input registers, for all analyzed parameter combinations.

File names follow the pattern `eff_<measurement>_<R>_<d>_<qd>.pdf`:

- `<measurement>`: `with` / `without` measurement of the output register,
- `<R>`: `big` / `small` variant of the parameter R,
- `<d>`, `<qd>`: `ceil` / `floor` variants of the parameters d and qd.

Each plot shows Tests 1--3, each with two lines: square roots of unity modulo N in general and non-trivial square roots of unity modulo N. The variant without output register measurement covers N <= 57.
