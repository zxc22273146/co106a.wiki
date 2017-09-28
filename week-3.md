* 半加器(halfadder)真值表
```
  a   b   sum   carry

  0   0    0      0

  0   1    1      0

  1   0    1      0

  1   1    0      1
```

* sum = ab/ + a/b = a XOR b

* carry = ab

***

* 全加器(fulladder)真值表
```
  a   b   c   sum   carry

  0   0   0    0      0

  0   0   1    1      0

  0   1   0    1      0

  0   1   1    0      1

  1   0   0    1      0

  1   0   1    0      1

  1   1   0    0      1

  1   1   1    1      1
```

* sum = a XOR b XOR c

* carry = ab + ac + bc