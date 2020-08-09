# Moving Data Around

Find out the matrix length Using ***Lenght function*** 
```
A = [1 2 3 4 5 6 7 8 9]
disp('Matrix Size')
length(A)
```
_**Output:**_
```
Matrix Size

ans =
     9
```
Loading Data file and find out the Data size by _**size() Function**_
```
load FeatureX.dat
load priceY.dat
size(FeatureX)
size(priceY)
```
_**Output:**_
```
ans =
   545     2
ans =
   545     1
```

**whos** _keyword _uses for checking all variables information
```
whos
```
_**Output:**_
```
Name            Size            Bytes  Class     Attributes

  A               1x9                72  double              
  B               3x3                72  double              
  FeatureX      545x2              8720  double              
  FullData      545x3             13080  double              
  Mtx             3x3                72  double              
  V              10x1                80  double              
  X               3x2                48  double              
  Y               3x2                48  double              
  Z               3x4                96  double              
  ans             1x2                16  double              
  priceY        545x1              4360  double              
```
**1-10** value _priceY _assign in variable **V** as a Column Vector _FeatureX(1,1)_ would find the one index by _1,1_. The **:** symbol
uses to define the range of index range. _FeatureX(:,2)_ define all value of 2 number column.
_FeatureX(234,:)_ define all value of 234 number row.
using the list [1 2 3 56] specifying the row of index _FeatureX([1 2 3 56],:)_.
```
V = priceY(1:10)
FeatureX(1,1)
FeatureX(:,2)
FeatureX(234,:)
FeatureX([1 2 3 56],:)
```
_**Output:**_
```
V =
    13300000
    12250000
    12250000
    12215000
    11410000
    10850000
    10150000
    10150000
     9870000
     9800000
ans =
        7420
I don't show the output FeatureX(:,2)
Cause of length size
ans =
        4160           3


ans =
        7420           4
        8960           4
        9960           3
        6000           3
```
**Joining **FeatureX Matrix and priceY Matrix in rows.
```
FullData = [FeatureX, priceY]
size(FullData)
%Another Example
X = [1 2;5 7;9 8]
Y = [12 45;5 18;98 3]
Mtx = [X,[123;564;98]]
```
**Output:**
I don't show the output FullData matrix. Cause of length size.
```
ans =

   545     3
X =

     1     2
     5     7
     9     8
Y =
    12    45
     5    18
    98     3
```
**Putting **all of the element of **Mtx** matrix into a column vector
```
Mtx(:)
```
**Output:**
```
Mtx =
     1     2   123
     5     7   564
     9     8    98


ans =
     1
     5
     9
     2
     7
     8
   123
   564
    98
```
**Concatenating **Matrix
```
X = [1 2;5 7;9 8];
Y = [12 45;5 18;98 3];
Z = [X Y]
SameZ = [X,Y]
VZ = [X;Y]
```
**Output:**
```
Z =
     1     2    12    45
     5     7     5    18
     9     8    98     3
SameZ =
     1     2    12    45
     5     7     5    18
     9     8    98     3

VZ =
     1     2
     5     7
     9     8
    12    45
     5    18
    98     3
``