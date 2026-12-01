# Advent of code 2026

## Day 1

Old fashioned with single excel function

```
=PRODUCT(TAKE(SORTBY(UNIQUE(A2:A1992);COUNTIF(A2:A1992;UNIQUE(A2:A1992));-1);3))
```