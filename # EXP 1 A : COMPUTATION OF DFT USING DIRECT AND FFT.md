# EXP 1 A : COMPUTATION OF DFT USING DIRECT AND FFT

# AIM: 

# To Obtain DFT and FFT of a given sequence in SCILAB. 

# APPARATUS REQUIRED: 
PC installed with SCILAB. 

# PROGRAM: 
// DISCRETE FOURIER TRANSFORM 
clc;
clear;
close;

// Input sequence
xn = [1 2 3 4 4 3 2 1];

// Time index
n1 = 0:1:length(xn)-1;

// Plot input sequence
subplot(3,1,1);
plot2d3(n1, xn);
xlabel('Time n');
ylabel('Amplitude xn');
title('Input Sequence');

// DFT calculation
j = sqrt(-1);
N = length(xn);
Xk = zeros(1, N);

for k = 0:N-1
    for n = 0:N-1
        Xk(k+1) = Xk(k+1) + xn(n+1) * exp((-j*2*%pi*k*n)/N);
    end
end

// Display DFT output
disp('DFT Output:');
disp(Xk);

// Frequency index
K1 = 0:1:length(Xk)-1;

// Magnitude spectrum
magnitude = abs(Xk);

subplot(3,1,2);
plot2d3(K1, magnitude);
xlabel('Frequency (k)');
ylabel('Magnitude');
title('Magnitude Spectrum');

// Phase spectrum
phase = atan(imag(Xk), real(Xk));

subplot(3,1,3);
plot2d3(K1, phase);
xlabel('Frequency (k)');
ylabel('Phase (Radians)');
title('Phase Spectrum');

# OUTPUT: 
<img width="2560" height="2097" alt="WhatsApp Image 2026-12-07 at 9 05 47 PM" src="https://github.com/user-attachments/assets/0432b4e9-45fd-4cad-a8a0-b2e1fafa4c4d" />




# RESULT: 
Thus the DTF the given sequence was compute using the direct DFT and the DFT algorithm in silab
