# EXP 1 B :  ANALYSIS OF DFT WITH AUDIO SIGNAL

# AIM: 

  To analyze audio signal by removing unwanted frequency. 

# APPARATUS REQUIRED: 
   
   PC installed with SCILAB/Python. 

# PROGRAM: 
~~~

clc;
clear;
close;

// ANALYSIS OF DFT WITH AUDIO SIGNAL

// Read audio file
[x, Fs] = wavread("audio.wav");

// Convert stereo audio to mono
if size(x,2) == 2 then
    x = (x(:,1) + x(:,2))/2;
end

// Number of samples
N = length(x);

// Time axis
t = (0:N-1)/Fs;

// Display audio information
disp("Sampling Frequency:");
disp(Fs);

disp("Number of Samples:");
disp(N);

// DFT using FFT
X = fft(x);

// Magnitude Spectrum
mag = abs(X);

// Frequency axis
f = (0:N-1)*Fs/N;

// Single-sided spectrum
half = floor(N/2);

f1 = f(1:half);
mag1 = mag(1:half);

// Phase Spectrum
phase = atan(imag(X),real(X));
phase1 = phase(1:half);

// Plot original audio signal
scf(1);
clf();

subplot(3,1,1);
plot(t,x);
xtitle("Original Audio Signal","Time (seconds)","Amplitude");
xgrid();

// Plot magnitude spectrum
subplot(3,1,2);
plot(f1,mag1);
xtitle("DFT Magnitude Spectrum","Frequency (Hz)","Magnitude");
xgrid();

// Plot phase spectrum
subplot(3,1,3);
plot(f1,phase1);
xtitle("DFT Phase Spectrum","Frequency (Hz)","Phase");
xgrid();

disp("DFT Analysis of Audio Signal Completed Successfully.");


~~~
# OUTPUT: 
<img width="659" height="390" alt="image" src="https://github.com/user-attachments/assets/e2c5d675-fac2-4b7d-8d9d-458f723ed7a8" />

<img width="680" height="496" alt="image" src="https://github.com/user-attachments/assets/db6ad253-bc2b-498a-87a8-e50e2d5f0676" />

# RESULTS

Thus, the DFT analysis of the audio signal was successfully performed using Scilab. The audio signal was read, transformed into the frequency domain using FFT, and its magnitude and phase spectra were obtained.

Important: This program uses the FFT algorithm to calculate the DFT of your recorded audio. It does not require any additional AI software or external audio-processing software.
