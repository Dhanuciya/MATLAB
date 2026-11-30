## EXPERIMENT 1: ECG Noise Removal and QRS Detection

## AIM:
To remove noise from an ECG signal and detect QRS complexes using MATLAB.

## INPUT FILE/PARAMETERS:
File name/model:ecg_sample.mat

## THEORY/PRINCIPLE:
ECG contains characteristic P, QRS and T waves and may be contaminated by baseline wander, powerline interference 
and high-frequency noise. A band-pass filter is used to emphasize QRS energy.Differentiation, squaring and moving-window
integration further enhance the QRS complexes before peak detection.

## PROCESSING FLOWCHART:
<img width="1082" height="262" alt="image" src="https://github.com/user-attachments/assets/95c04dfb-be51-4014-8e83-0f69ca144df9" />


## PROCEDURE
1. Load the ECG and inspect its duration and amplitude.
2. Remove the DC component.
3. Design and apply a 5–15 Hz Butterworth band-pass filter
4. Differentiate and square the filtered ECG.
5. Apply a 150 ms moving-window integration.
6. Detect QRS candidates using minimum height and minimum distance.
7. Calculate RR intervals and estimated heart rate.

## OBSERVATIONS:
1. Sampling frequency = 360Hz
2. Signal Duration =10.00 seconds
3. Detected QRS Complexes = 12
4. Estimated heart rate/ mean RR interval= 75.19 bpm


## OUTPUT:
## FIGURE 1 - RAW ECG
<img width="765" height="633" alt="EXP1_FIG1" src="https://github.com/user-attachments/assets/a3a0936f-3ec1-4eda-aaf4-ab2e4af9cf3c" />


## FIGURE 2 - ECG AFTER BASELINE CORRECTION AND SMOOTHING
<img width="765" height="633" alt="EXP1_FIG2" src="https://github.com/user-attachments/assets/cd97f7d1-a3fb-41df-85c1-23512ee05055" />


## FIGURE 3- MOVING WINDOW INTEGRATED ECG
<img width="741" height="634" alt="EXP1_FIG3" src="https://github.com/user-attachments/assets/01f195bc-ab3b-48a3-aa71-80f440f41224" />


## FIGURE 4- FILTERD ECG WITH DETECTED QRS CANDIDATES
<img width="765" height="633" alt="EXP1_FIG4" src="https://github.com/user-attachments/assets/b9c5fb92-b223-4f51-a688-b60af618e79a" />


## RESULT:
The experiment was performed successfully using MATLAB. The input was processed according to the 
stated method and the expected biomedical output was obtained.
