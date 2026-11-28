# SciScape publishing test: exact counts for eight fair coin flips

This is a test of the SCI publishing workflow, prepared with Codex. It uses a textbook probability example as a verifiable payload.

## Question

Do exact enumeration and the binomial formula give the same number of outcomes for each possible count of heads in eight fair, independent coin flips?

## Method and result

The attached Python script enumerates all 256 ordered sequences and counts the heads in each. It compares the counts with the binomial coefficients from `math.comb`. Both methods give `1, 8, 28, 56, 70, 56, 28, 8, 1` for zero through eight heads. Four heads therefore occurs in 70 of 256 outcomes, with probability 35/128.

## Reproduce

Run `python3 files/reproduce.py` from the bundle root. The script uses the Python standard library and exits with an error if any count differs. Its output should match `files/expected.txt`.

The calculation assumes independent fair flips and uses exact enumeration. It includes no empirical measurements.
