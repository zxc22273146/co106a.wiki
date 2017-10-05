* (x,y) = 0
```
  1    x = 0

  0    x 不變

  1    y = 0

  0    y 不變

  1    out = x + y = 0 + 0 = 0

  0    out 不變
```
* (x,y) = !x
```
  0    x

  0    x 不變

  1    y = 0

  1    y = !y = 11...1

  0    out = x & !y = x & 11...1 = x

  1    out = !out = !x
```
* (x,y) = -1
```
  1    x = 0

  1    x = !x = 11...1

  1    y = 0

  0    y 不變

  1    out = x + y = 11...1 + 0 = 11...1 = -1

  0    out 不變
```
* (x,y) = x - 1
```
  0    x

  0    x 不變

  1    y = 0

  1    y = !y = 11...1

  1    out = x + y = x + 11...1 = x - 1

  0    out 不變
```
* (x,y) = x - y
```
  0    x

  1    x = !x

  0    y

  0    y 不變

  1    out = !x + y

  1    out = !out = ! ( !x + y ) = x * !y = x - y
```
* (x,y) = x | y
```
  0    x

  1    x = !x

  0    y

  1    y = !y

  0    out = !x * !y

  1    out = !out = ! ( !x * !y ) = x + y
```