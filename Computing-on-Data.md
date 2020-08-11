#Define Matrix A and B
```
A = [1 2; 3 4; 5 6];
B = [2 4; 6 8; 10 12];
```
Calculating **_A .* B_**(dot product A and B), **_B .^ 2_** (B to the power 2). **_A ./ 2_** (A divided by 2). **_log(B)_** means calculating the logarithm of B. **_exp(B)_** mean calculating exponential of B. _**A + ones(length(A),2)**_ (Al of the element increase by one). **A'** means A transpose. _**[val, ind] = max(A)**_ (val is a maximum value by index number ind. _**A < 3**_ mean which element greater than 3. **_[r,c] = find(A < 3)_** is finding the index by **A < 3** conditions, here is r mean row and c mean column. _**sum(A,1)**_ mean sum the column-wise all of the element. _**sum(A,2)**_ mean total all of those elements row-wise.
```
A .* B
B .^ 2
A ./ 2
log(B)
exp(B)
A + ones(length(A),2)
A'
[val, ind] = max(A)
A < 3
[r,c] = find(A < 3)
sum(A,1)
sum(A,2)
```
**Output:**
```
A .* B =
     2     8
    18    32
    50    72

B .^ 2 =
     4    16
    36    64
   100   144

A ./ 2 =
    0.5000    1.0000
    1.5000    2.0000
    2.5000    3.0000

log(B) =
    0.6931    1.3863
    1.7918    2.0794
    2.3026    2.4849

exp(B) =
   1.0e+05 *
    0.0001    0.0005
    0.0040    0.0298
    0.2203    1.6275


A + ones(length(A),2) =
     2     3
     4     5
     6     7

A' =
     1     3     5
     2     4     6

val =
     5     6

ind =
     3     3

A < 3 =
  3×2 logical array
   1   1
   0   0
   0   0

r =
     1
     1

c =
     1
     2

sum(A,1)=
     9    12

sum(A,2)=
     3
     7
    11
```

_**floor(C)**_ means all of the columns converted to floor number. For instance, if an element is 3.56, it will be converted to 3. **_ceil(C)_** will convert to the ceiling. For Example, 3.56 will convert to 4. **_max(A,[],1)_** mean find out those maximum elements by column-wise. **_max(A,[],2)_** mean display those maximum elements by row-wise. **_pinv(A)_** mean inversing the A matrix.
```
C = [2.3 4.7 3.56; 5.8 4.1 7.1];
floor(C)
ceil(C)
max(A,[],1)
max(A,[],2)
pinv(A)
```
**Output:**
```
floor(C) =
     2     4     3
     5     4     7

ceil(C) =
     3     5     4
     6     5     8

max(A,[],1) =
     5     6

max(A,[],2) =
     2
     4
     6

pinv(A) =
   -1.3333   -0.3333    0.6667
    1.0833    0.3333   -0.4167
```

**_eye(9)_** is defining a diagonal matrix, **_flipud(eye(9))_** mean defining inverse diagonal matrix.
```
eye(9)
flipud(eye(9))
```
**Output:**
```
eye(9) =

     1     0     0     0     0     0     0     0     0
     0     1     0     0     0     0     0     0     0
     0     0     1     0     0     0     0     0     0
     0     0     0     1     0     0     0     0     0
     0     0     0     0     1     0     0     0     0
     0     0     0     0     0     1     0     0     0
     0     0     0     0     0     0     1     0     0
     0     0     0     0     0     0     0     1     0
     0     0     0     0     0     0     0     0     1


flipud(eye(9)) =

     0     0     0     0     0     0     0     0     1
     0     0     0     0     0     0     0     1     0
     0     0     0     0     0     0     1     0     0
     0     0     0     0     0     1     0     0     0
     0     0     0     0     1     0     0     0     0
     0     0     0     1     0     0     0     0     0
     0     0     1     0     0     0     0     0     0
     0     1     0     0     0     0     0     0     0
     1     0     0     0     0     0     0     0     0
```
