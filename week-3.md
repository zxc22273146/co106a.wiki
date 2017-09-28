* 半加器真值表
```
  a   b   sum   carry

  0   0    0      0

  0   1    1      0

  1   0    1      0

  1   1    0      1
```
* carry=ab

* sum=ab/+a/b=XOR

***

* 全加器真值表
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