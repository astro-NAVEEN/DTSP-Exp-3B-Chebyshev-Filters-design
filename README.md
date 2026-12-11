# EXP 3B: IIR-CHEBYSHEV-FITER-DESIGN

## AIM: 

 To design an IIR Chebyshev filter  using SCILAB. 

## APPARATUS REQUIRED: 
PC installed with SCILAB. 

## PROGRAM (LPF): 
~~~scilab
clc;
clear;
clf;

n = 4;                  // Filter order
fc = 0.2;               // Normalized cutoff frequency (f/fs)
ripple = [0.1, 0];      // Passband ripple (delta1 = 0.1)

// Design IIR Chebyshev Type I Low-Pass Filter
hz = iir(n, 'lp', 'cheb1', [fc, 0], ripple);
[hzm, fr] = frmag(hz, 256);

plot(fr, hzm, 'b');
title('IIR Chebyshev Type I Low-Pass Filter');
xlabel('Normalized Frequency (f/fs)');
ylabel('Magnitude');
xgrid();
~~~

## PROGRAM (HPF): 
~~~scilab
clc;
clear;
clf;

n = 4;                  // Filter order
fc = 0.25;              // Normalized cutoff frequency (f/fs)
ripple = [0.1, 0];      // Passband ripple

// Design IIR Chebyshev Type I High-Pass Filter
hz = iir(n, 'hp', 'cheb1', [fc, 0], ripple);
[hzm, fr] = frmag(hz, 256);

plot(fr, hzm, 'r');
title('IIR Chebyshev Type I High-Pass Filter');
xlabel('Normalized Frequency (f/fs)');
ylabel('Magnitude');
xgrid();
~~~


## PROGRAM (BPF):
~~~scilab
clc;
clear;
clf;

n = 4;                  // Filter order
f1 = 0.15;              // Lower normalized cutoff frequency
f2 = 0.35;              // Upper normalized cutoff frequency
ripple = [0.1, 0];      // Passband ripple

// Design IIR Chebyshev Type I Band-Pass Filter
hz = iir(n, 'bp', 'cheb1', [f1, f2], ripple);
[hzm, fr] = frmag(hz, 256);

plot(fr, hzm, 'g');
title('IIR Chebyshev Type I Band-Pass Filter');
xlabel('Normalized Frequency (f/fs)');
ylabel('Magnitude');
xgrid();
~~~



## PROGRAM (BSF): 
~~~scilab
clc;
clear;
clf;

n = 4;                  // Filter order
f1 = 0.15;              // Lower normalized cutoff frequency
f2 = 0.35;              // Upper normalized cutoff frequency
ripple = [0.1, 0];      // Passband ripple

// Design IIR Chebyshev Type I Band-Stop Filter
hz = iir(n, 'sb', 'cheb1', [f1, f2], ripple);
[hzm, fr] = frmag(hz, 256);

plot(fr, hzm, 'm');
title('IIR Chebyshev Type I Band-Stop Filter');
xlabel('Normalized Frequency (f/fs)');
ylabel('Magnitude');
xgrid();
~~~


## OUTPUT (LPF) : 

<img width="374" height="290" alt="image" src="https://github.com/user-attachments/assets/dccde4ec-8b7f-44fe-aafd-b18b85108c8d" />


## OUTPUT (HPF) : 

<img width="400" height="288" alt="image" src="https://github.com/user-attachments/assets/2aab4ece-b96a-48aa-adb2-24e9c5c45590" />


## OUTPUT (BPF) : 

<img width="370" height="301" alt="image" src="https://github.com/user-attachments/assets/47e29bae-fe8a-4448-8a19-1f06c2214c28" />


## OUTPUT (BSF) : 

<img width="393" height="289" alt="image" src="https://github.com/user-attachments/assets/de3972f6-7e88-4bbe-bc2e-e49945f08e33" />


## RESULT: 

Thus, IIR Chebyshev Type I Low-Pass, High-Pass, Band-Pass, and Band-Stop digital filters were designed, and their magnitude responses were plotted and verified using Scilab.
