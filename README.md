# Multirate Signal Processing- Decimation and Interpolation
#          Multirate Signal Processing- Decimation and Interpolation
# AIM: 
          
  To perform decimation and interpolation operations on a disctrete time signal and study the spectrum using SCILAB 

# APPARATUS REQUIRED: 

  PC Installed with SCILAB 

# PROGRAM for Decimation and Interpolation 

clc;

clear;

close;

// Parameters

Fs = 1000;

f = 50;

N = 100;

// Original signal

t = (0:N-1)/Fs;

x = sin(2*%pi*f*t);

// Add noise

noise = 0.4 * rand(1,N,"normal");

xn = x + noise;

// Interpolation

L = 2;

xi = zeros(1,L*N);

for i = 1:N

    xi((i-1)*L+1) = xn(i);
    
end


Fsi = L*Fs;

ti = (0:length(xi)-1)/Fsi;


// Decimation

M = 2;

xd = xi(1:M:length(xi));

Fsd = Fsi/M;

td = (0:length(xd)-1)/Fsd;

// Frequency response

X = fft(xn);

faxis = (0:N-1)*Fs/N;

Xmag = abs(X)/N;

// ---------------- 2 x 2 DISPLAY ----------------

figure(1);

// 1. Original Signal

subplot(2,2,1);

plot(t,x);

xtitle("Original Signal","Time (s)","Amplitude");

xgrid();


// 2. Noisy Signal

subplot(2,2,2);

plot(t,xn);

xtitle("Noisy Signal","Time (s)","Amplitude");

xgrid();

// 3. Frequency Response

subplot(2,2,3);

plot(faxis,Xmag);

xtitle("Frequency Response","Frequency (Hz)","Magnitude");

xgrid();

// 4. Interpolated Signal

subplot(2,2,4);

plot(ti,xi);

xtitle("Interpolated Signal","Time (s)","Amplitude");

xgrid();

// ---------------- DECIMATED SIGNAL ----------------

figure(2);

plot(td,xd);

xtitle("Decimated Signal","Time (s)","Amplitude");

xgrid();





# OUTPUT and spectrum for Interpolation

<img width="1905" height="1047" alt="image" src="https://github.com/user-attachments/assets/081ee21d-c4dd-4a42-9c6c-ee164f484bdf" />


<img width="1908" height="1010" alt="image" src="https://github.com/user-attachments/assets/49bca8e1-86c0-4708-b26d-d66b00c50d06" />


# RESULT

  Thus The program to perform decimation and interpolation operations on a discrete time signal and the spectrum using SCILAB 
