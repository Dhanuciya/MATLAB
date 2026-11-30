# EXPERIMENT 2: EEG Frequency Band Analysis

## AIM:
To analyse EEG frequency content and calculate the power in standard EEG bands.

## INPUT:
One EEG channel and its sampling frequency. Example: eeg_sample.mat containing eeg and fs = 256 
Hz.

## INPUT FILE/PARAMETERS:
File name/model:eeg_sample.mat

## THEORY/PRINCIPLE:
EEG can be analysed in the frequency domain using power spectral density. The spectrum is divided 
into delta, theta, alpha, beta and gamma teaching bands, and numerical integration of PSD 
estimates the power in each band.

## PROCESSING FLOWCHART:
<img width="1182" height="272" alt="image" src="https://github.com/user-attachments/assets/5ce48dbe-00ca-4ac9-a7b6-bc117f6d84f2" />


## PROCEDURE:
1.  Load the EEG signal and its sampling frequency.
2.  Remove the trend from the EEG signal.
3.  Estimate the Power Spectral Density (PSD) using Welch's method.
4.  Define the five standard EEG frequency bands. Define the five frequency bands.
5.  Calculate the power in each band by integrating the PSD.
6.  Plot the absolute and relative power of each frequency band.
7.  Identify the dominant EEG frequency band.

## OBSERVATIONS:
1. Input file = eeg_sample.mat
2. Sampling frequency = 256.00 Hz
3. Signal duration = 30.00 seconds
4. Number of samples = 7680
5. PSD segments averaged = 14

## OUTPUT:
## FIGURE 1 - RAW EEG SIGNAL
<img width="771" height="633" alt="EXP2_FIG1" src="https://github.com/user-attachments/assets/5de9883e-43f5-4aa3-a861-1508bf50af8f" />

## FIGURE 2 - DETENDED EEG
<img width="771" height="633" alt="EXP2_FIG2" src="https://github.com/user-attachments/assets/46d1f022-f8b7-40af-83ee-d6779b1ec56b" />

## FIGURE 3 - EEG POWER SPECTRAL DENSITY
<img width="776" height="633" alt="EXP2_FIG3" src="https://github.com/user-attachments/assets/a93cd617-bbdf-4011-9597-d4040c4c6f12" />

## FIGURE 4 - ABSOLUTE EEG BAND POWER
<img width="766" height="633" alt="EXP2_FIG4" src="https://github.com/user-attachments/assets/8c5efcdd-7d7d-4c5d-84f1-cfc83b0f4158" />

## FIGURE 5 - RELATIVE EEG BAND POWER
<img width="743" height="633" alt="EXP2_FIG5" src="https://github.com/user-attachments/assets/c75fe907-db5a-4470-98ec-249b5bfb3d24" />

## RESULT:
The experiment was successfully performed using MATLAB to analyse EEG frequency bands, calculate their absolute and relative power, and identify the dominant frequency band.
