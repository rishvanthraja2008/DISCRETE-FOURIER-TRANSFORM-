# EXP 1 A : COMPUTATION OF DFT USING DIRECT AND FFT

# AIM: 

# To Obtain DFT and FFT of a given sequence in SCILAB. 

# APPARATUS REQUIRED: 
PC installed with SCILAB. 

# PROGRAM: 
```
clc;
clear;
close;

// Input sequence
x = [1 2 3 4];

// Number of samples
N = length(x);

// Direct DFT computation
X_direct = zeros(1,N);

for k = 0:N-1
    for n = 0:N-1
        X_direct(k+1) = X_direct(k+1) + ...
        x(n+1)*exp(-%i*2*%pi*k*n/N);
    end
end

// FFT computation
X_fft = fft(x);

// Display results
disp("Input Sequence:");
disp(x);

disp("DFT using Direct Method:");
disp(X_direct);

disp("DFT using FFT Method:");
disp(X_fft);

// Plot magnitude spectrum
k = 0:N-1;

scf(1);
subplot(2,1,1);
plot(k,abs(X_direct));
xtitle("DFT using Direct Method","Frequency Index","Magnitude");
xgrid();

subplot(2,1,2);
plot(k,abs(X_fft));
xtitle("DFT using FFT Method","Frequency Index","Magnitude");
xgrid();

```

# OUTPUT: 
Input Sequence:

[1 2 3 4]

DFT using Direct Method:

[-0.0000 - 0.0000i, -2.0000 + 2.0000i, -2.0000 - 0.0000i, -2.0000 - 2.0000i]

DFT using FFT Method:

[-0.0000 + 0.0000i, -2.0000 + 2.0000i, -2.0000 + 0.0000i, -2.0000 - 2.0000i]

Note: Small differences in decimal values may occur due to numerical precision.

Graphical Output: image image
<img width="1535" height="862" alt="image" src="https://github.com/user-attachments/assets/57e29a83-8807-4bca-9fd1-91bd7eaa1094" />
<img width="1535" height="802" alt="image" src="https://github.com/user-attachments/assets/263b8626-f38f-4045-ac64-cb76f8d7a686" />


# RESULT: 
Thus, the Discrete Fourier Transform (DFT) and Fast Fourier Transform (FFT) of the given input sequence were successfully computed using SCILAB. The results obtained using both methods were verified and found to be identical.
