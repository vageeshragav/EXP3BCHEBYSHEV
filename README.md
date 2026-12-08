# EXP 3B: IIR CHEBYSHEV FILTER DESIGN USING SCILAB

## AIM
To design and analyze IIR Chebyshev filters using Scilab and obtain the frequency response of Low Pass, High Pass, Band Pass and Band Stop filters.

## SOFTWARE REQUIRED
- Scilab 6.1.1
- Computer or Laptop

## THEORY

A Chebyshev filter is an IIR filter that provides a sharper transition between the passband and stopband compared to a Butterworth filter of the same order.

Chebyshev filters are classified into two types:

1. **Chebyshev Type-I:** Contains ripple in the passband and a monotonic stopband.
2. **Chebyshev Type-II:** Has a monotonic passband and ripple in the stopband.

### Types of Chebyshev Filters

- **Low Pass Filter (LPF):** Allows low-frequency signals and attenuates high-frequency signals.
- **High Pass Filter (HPF):** Allows high-frequency signals and attenuates low-frequency signals.
- **Band Pass Filter (BPF):** Allows signals within a specified frequency range.
- **Band Stop Filter (BSF):** Rejects signals within a specified frequency range.

## DESIGN SPECIFICATIONS

| Parameter | Value |
|---|---|
| Filter order (N) | 4 |
| Sampling frequency (Fs) | 1000 Hz |
| LPF/HPF cut-off frequency | 100 Hz |
| BPF/BSF lower frequency | 100 Hz |
| BPF/BSF upper frequency | 300 Hz |
| Filter type | Chebyshev Type-I |
| Ripple parameter | 0.05 |

## PROGRAM 1: LOW PASS CHEBYSHEV FILTER

```scilab
clc;
clear;
close;

// LOW PASS CHEBYSHEV FILTER

N = 4;
Fs = 1000;
Fc = 100;

Wn = Fc/Fs;
delta = [0.05 0.05];

hz = iir(N,"lp","cheb1",Wn,delta);

disp("Low Pass Chebyshev Filter:");
disp(hz);

[H,f] = frmag(hz,512);

Hdb = 20*log10(abs(H)+%eps);

plot(f*Fs,Hdb);
xlabel("Frequency (Hz)");
ylabel("Magnitude (dB)");
title("Low Pass Chebyshev Filter");
xgrid();
```

## PROGRAM 2: HIGH PASS CHEBYSHEV FILTER

```scilab
clc;
clear;
close;

// HIGH PASS CHEBYSHEV FILTER

N = 4;
Fs = 1000;
Fc = 100;

Wn = Fc/Fs;
delta = [0.05 0.05];

hz = iir(N,"hp","cheb1",Wn,delta);

disp("High Pass Chebyshev Filter:");
disp(hz);

[H,f] = frmag(hz,512);

Hdb = 20*log10(abs(H)+%eps);

plot(f*Fs,Hdb);
xlabel("Frequency (Hz)");
ylabel("Magnitude (dB)");
title("High Pass Chebyshev Filter");
xgrid();
```

## PROGRAM 3: BAND PASS CHEBYSHEV FILTER

```scilab
clc;
clear;
close;

// BAND PASS CHEBYSHEV FILTER

N = 4;
Fs = 1000;
Fc1 = 100;
Fc2 = 300;

Wn = [Fc1/Fs Fc2/Fs];
delta = [0.05 0.05];

hz = iir(N,"bp","cheb1",Wn,delta);

disp("Band Pass Chebyshev Filter:");
disp(hz);

[H,f] = frmag(hz,512);

Hdb = 20*log10(abs(H)+%eps);

plot(f*Fs,Hdb);
xlabel("Frequency (Hz)");
ylabel("Magnitude (dB)");
title("Band Pass Chebyshev Filter");
xgrid();
```

## PROGRAM 4: BAND STOP CHEBYSHEV FILTER

```scilab
clc;
clear;
close;

// BAND STOP CHEBYSHEV FILTER

N = 4;
Fs = 1000;
Fc1 = 100;
Fc2 = 300;

Wn = [Fc1/Fs Fc2/Fs];
delta = [0.05 0.05];

hz = iir(N,"sb","cheb1",Wn,delta);

disp("Band Stop Chebyshev Filter:");
disp(hz);

[H,f] = frmag(hz,512);

Hdb = 20*log10(abs(H)+%eps);

plot(f*Fs,Hdb);
xlabel("Frequency (Hz)");
ylabel("Magnitude (dB)");
title("Band Stop Chebyshev Filter");
xgrid();
```

## EXPECTED OUTPUTS

| Filter | Expected response |
|---|---|
| LPF | Passes frequencies below 100 Hz |
<img width="1535" height="846" alt="image" src="https://github.com/user-attachments/assets/935d3cc5-a112-4a79-bb4e-db4f60f8a6e6" />

| HPF | Passes frequencies above 100 Hz |
<img width="1535" height="862" alt="image" src="https://github.com/user-attachments/assets/2d48e3dd-0357-4c1c-a753-60a7dd5c5949" />


| BPF | Passes frequencies between 100 Hz and 300 Hz |
<img width="1535" height="796" alt="image" src="https://github.com/user-attachments/assets/5d5a1d89-c332-47ef-bb65-7c2fcc066479" />


| BSF | Rejects frequencies between 100 Hz and 300 Hz |
<img width="1533" height="782" alt="image" src="https://github.com/user-attachments/assets/9254e653-908d-4e28-9a2d-e160df1a7fe6" />

CALCULATION
<img width="1535" height="786" alt="image" src="https://github.com/user-attachments/assets/2ed91f7d-40a7-439d-b905-f8bbc708bf06" />

The frequency response graphs should show the corresponding passband and stopband characteristics. Chebyshev Type-I filters exhibit passband ripple.

## RESULT

Thus, the IIR Chebyshev Low Pass, High Pass, Band Pass and Band Stop filters were designed successfully using Scilab. Their frequency responses were obtained and analyzed.


