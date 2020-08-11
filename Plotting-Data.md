Define t variable and draw a sinusoidal and cosinusoidal diagram using _**plot()**_ function.
```
t = [0:0.01:0.98];
sinosoidal = sin(2*pi*4*t);
plot(t,sinosoidal)
```
**_Output:_**  
![sinusoidal diagram](https://github.com/jacknayem/PracticeMatLab/blob/master/images/Sinusoidal.png)

```
cosinusoidal = cos(2*pi*4*t);
%plot(t,cosinusoidal)
```
**_Output:_**  
![Cosinusoidal diagram](https://github.com/jacknayem/PracticeMatLab/blob/master/images/cosinusoidal.png)  

Drawing both sinusoidal and sinusoidal function, adding xlabel, yalabel, legend and title.
```
plot(t,cosinusoidal)
hold on
plot(t,sinosoidal)
xlabel('Sinosoidal and Cosinosoidal')
ylabel('Time')
legend('sin','cos')
title('Draw a sinosoidal and cosinosoidal Graph')
```
**_Output:_**  
![Sinusoidal and Cosinusoidal Diaram](https://github.com/jacknayem/PracticeMatLab/blob/master/images/Sinusoidal%20and%20cosinusoidal.png)
```
subplot(1,2,1)
plot(t, sinosoidal)
xlabel('Sinosoidal')
ylabel('Time')
title('sinosoidal Graph')
subplot(1,2,2)
plot(t, cosinusoidal)
xlabel('Cosinosoidal')
ylabel('Time')
title('Cosinosoidal Graph')
```
**_Output:_**  
![Sinosoidal and Cosinusoidal Graph](https://github.com/jacknayem/PracticeMatLab/blob/master/images/Subplot%20sin%20and%20cos.png)  
Define a Matrix and draw a _**imagesc**_.
```
A = magic(9);
imagesc(A);
```
**_Output:_**  
![imagesc](https://github.com/jacknayem/PracticeMatLab/blob/master/images/imagesc.png)
```
imagesc(A), colorbar, colormap gray
```
**_Output:_**  
![images gray with colorbar and colormap](https://github.com/jacknayem/PracticeMatLab/blob/master/images/imagesc%20gray.png)