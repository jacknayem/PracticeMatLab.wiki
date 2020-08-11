Define **v** column vector and squaring using for loop
```
v = zeros(10,1);
for i=1:10,
    v(i) = i^2;
end;
disp(v)
```
**Output:**
```
     1
     4
     9
    16
    25
    36
    49
    64
    81
   100
```
```
number = 1:10;
for i=number,
    disp(i*i);
end;
```
**Output:**
```
     1
     4
     9
    16
    25
    36
    49
    64
    81
   100
```
**While loop**
```
i = 1;
while i < 5,
    fprintf('The value of 23 * %d = %d\n',i,23*i)
    i = i+1;
end;
```
**Output:**
```
The value of 23 * 1 = 23
The value of 23 * 2 = 46
The value of 23 * 3 = 69
The value of 23 * 4 = 92
```
```
I am using **if** condition inside **while loop** for finding Even number
i = 1;
while i < 10,
    if mod(i,2) == 0,
        fprintf('%d is even\n',i);
    end;
    i = i + 1;
end;
```
**Output:**
```
2 is even
4 is even
6 is even
8 is even
```
