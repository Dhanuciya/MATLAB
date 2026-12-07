# EXPERIMENT 9 Simulink Model for Physiological Systems
## AIM 
To create and simulate a simple closed-loop physiological system using Simulink. 
## INPUT
No external dataset is required. Inputs are the reference step, controller gain, transfer function, solver and simulation time. 
## INPUT FILE / PARAMETERS 
File name/model: sample_ct.dcm
## THEORY / PRINCIPLE 
Simulink represents dynamic systems as connected blocks. The model contains a reference input, error summation, proportional controller, physiological plant, sensor feedback and Scope. 
## PROCESSING FLOWCHART
<img width="1063" height="322" alt="image" src="https://github.com/user-attachments/assets/65d6ce59-ea5a-4463-835d-0bb5d1a0dc5c" />
## PROCEDURE
1. Open or create the Simulink model.
2. Add Step, Sum, Gain, Transfer Function, Scope and feedback blocks.
3. Connect the forward and feedback paths.
4. Set the solver and stop time.
5. Run the simulation.
6. Inspect the Scope waveform.
7. Record response characteristics and attach the block diagram.
## OUTPUT

## FIGURE 1: Biomedical Physiological Feedback-Simulink
<img width="1227" height="685" alt="EXP9_FIG1" src="https://github.com/user-attachments/assets/720541b6-7a56-4779-a324-09ea860ece1d" />

## RESULT
The experiment was performed successfully using MATLAB. The input was processed according to the stated method and the expected biomedical output was obtained.
