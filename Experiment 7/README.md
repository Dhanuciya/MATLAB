# EXPERIMENT 7 Blood Pressure Regulation Models
## AIM  
To simulate simplified negative-feedback regulation of blood pressure and study disturbance rejection. 
## INPUT
No external dataset is required. Inputs are reference BP, initial BP, controller gain, time constant and disturbance. 
## INPUT FILE / PARAMETERS 
File name/model: sample_ct.dcm
## THEORY / PRINCIPLE 
A feedback controller compares measured pressure with a desired reference. The controller produces a compensatory signal. A temporary disturbance demonstrates how the closed loop responds and returns toward the reference.
## PROCESSING FLOWCHART
<img width="1042" height="320" alt="image" src="https://github.com/user-attachments/assets/0d82f641-457e-49a8-af34-8894ba05900b" />
## PROCEDURE 
1. Set reference and initial pressure. 
2. Create a temporary disturbance. 
3. Calculate pressure error. 
4. Generate a proportional control signal. 
5. Simulate the physiological plant. 
6. Plot reference and controlled pressure. 
7. Compare several controller gains.
## OUTPUT
## FIGURE 1: Simplified Blood Pressure Regulation
<img width="766" height="623" alt="EXP7_FIG1" src="https://github.com/user-attachments/assets/ee53d442-34aa-415e-aab4-f670ad44346e" />

## FIGURE 2: Disturbance and Feedback Control
<img width="762" height="623" alt="EXP7_FIG2" src="https://github.com/user-attachments/assets/2844d0ff-4ea8-4160-ad0d-632b1854ab58" />

## FIGURE 3: Effect of Feedback Gain
<img width="766" height="623" alt="EXP7_FIG3" src="https://github.com/user-attachments/assets/6026e6eb-42f2-45e7-804c-0a0e9232fdf6" />

## RESULT 
The experiment was performed successfully using MATLAB. The input was processed according to the stated method and the expected biomedical output was obtained.
