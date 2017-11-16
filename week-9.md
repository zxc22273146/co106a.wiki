* m[0]=3+5-8

```
  @ 3    //A=3

  D=A    //D=3

  @ 5    //A=5

  D=D+A    //D=D+A

  @ 8    //A=8

  D=D-A    //D=8-8

  @ 0    //A=0

  M=D    //M[0]=D
```

* m[i]=i+7-j

```
  @ i

  D=A

  @ 7

  D=D+A

  @ j

  D=D-A

  @ 1    //令位址為1

  M=D
```

* max(a,b){

  if(a>b)

  r=a

  else

  r=b

  }

```
  @ a    //A=16

  D=M    //D=m[16]=a

  @ b    //A=17

  D=D-M    //D=a-b=m[16]-m[17]

  @ else    //if(a-b>0)

  D;JGT    //goto(label)

  @ b    //

  D=M    //

  @ r    //

  M=D    //r=b

  @ end    //

  0;JMP    //goto end

  @ a    //

  D=M    //

  @ r    //

  M=D    //r=a
```

```
  程式碼簡化(實際上還是要寫完整的)

  @ a

  D=M

  @ b

  D=D-M

  D=a

  D=D-b

  if(D>0) goto(label)

  r=b

  goto end

  r=a
```

* R2=R1*R0

  R2=0

  while(R1>0){

  R2=R2+R0

  R1=R1-1

  }