# Ackermann

The Ackermann function in Python, written with an explicit stack instead of recursion, for students who want to watch it run.

```console
$ python ackermann.py
A(1,3) = 5
A(2,3) = 9
A(3,2) = 29
A(4,0) = 13
étape          1 | n = 4     | pile = [4] (taille 1)
étape          5 | n = 0     | pile = [3, 3, 3, 3, 4] (taille 5)
étape         10 | n = 1     | pile = [3, 3, 2, 1, 1] (taille 7)
étape       1000 | n = 19    | pile = [0, 0, 0, 0, 0] (taille 37)
étape    1000000 | n = 697   | pile = [0, 0, 0, 0, 0] (taille 724)
étape   50000000 | n = 887   | pile = [0, 0, 0, 0, 1] (taille 8935)
A(4,4) = abandonné après 50,000,001 étapes (trop long)
```

🇫🇷 La fonction d'Ackermann en Python, avec une pile explicite, pour voir les étapes intermédiaires défiler.

## Try it

Python 3, no dependency. On Linux, type `python3` instead of `python`.

```console
$ git clone https://github.com/Zlarien/ackermann.git
$ cd ackermann
$ python -c "from ackermann import ackermann; print(ackermann(2, 3))"
(9, 44)
```

The function returns the value and the number of steps.

## How it works

Everything is in [ackermann.py](ackermann.py). A list holds the pending values of `m`; each loop turn pops one and applies one of the three rules of the definition. An optional step limit stops the computation and returns `None`.

## Tests

No test suite. The first lines of the output above can be checked by hand, for example A(3,2) = 2^(2+3) - 3 = 29.

## Limits

- A(4,4) is out of reach: the result is a tower of powers of 2. The script gives up after 50 million steps.
- The whole script takes from under one minute to about two on a laptop, almost all of it on A(4,4).
- Output is in French.

## Context

Written after an algorithms tutorial class (third-year computer science, Université d'Évry Paris-Saclay), where computing the function by hand quickly became too long.
