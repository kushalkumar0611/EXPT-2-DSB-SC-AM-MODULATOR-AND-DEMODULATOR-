# EXPT-2-DSB-SC-AM-MODULATOR-AND-DEMODULATOR-
Simulation of DSB-SC AM modulator and demodulator using SCILAB. This experiment demonstrates the generation of a Double Sideband Suppressed Carrier signal and recovery of the original message signal using coherent detection. Includes signal generation, modulation, demodulation and waveform analysis.
# AIM: 
DSB-SC-AM MODULATOR AND DEMODULATOR 
To write a program to perform DSBSC modulation and demodulation using 
SCI LAB and study its spectral characteristics 
# EQUIPMENTS REQUIRED 
 Computer with i3 Processor 
 SCI LAB  
Note: Keep all the switch faults in off position 
# Algorithm: 
1. Define Parameters: 
 Fs: Sampling frequency. 
 T: Duration of the signal. 
 Fc: Carrier frequency. 
 Fm: Frequency of the message signal. 
 Amplitude: Maximum amplitude of the message signal. 
2. Generate Signals: 
 Message Signal: A sinusoidal signal that will be modulated. 
 Carrier Signal: A high-frequency sinusoidal signal used for modulation. 
3. DSBSC Modulation: 
 Modulated Signal: Multiply the message signal by the carrier signal to 
produce the DSBSC signal. 
4. DSBSC Demodulation: 
 Multiplication: Multiply the modulated signal by the carrier signal to get the 
product of the message signal with itself (i.e., the original message signal plus 
high-frequency components). 
 Low-pass Filtering: Apply a Butterworth low-pass filter to remove the high
frequency components and recover the original message signal. 
5. Visualization: 
Plot the message signal, carrier signal, DSBSC modulated signal, and the recovered signal 
after demodulation. 
# Procedure 
 Refer Algorithms and write code for the experiment. 
 Open SCILAB in System 
 Type your code in New Editor 
 Save the file 
 Execute the code 
 If any Error, correct it in code and execute again 
 Verify the generated waveform using Tabulation and Model Waveform 
**#CODE**
<img width="952" height="1280" alt="image" src="https://github.com/user-attachments/assets/5c71128a-30b7-4e96-bf42-ea215661ce22" />
<img width="720" height="1280" alt="image" src="https://github.com/user-attachments/assets/ea6417d3-a960-463f-9d03-fcaacc42d215" />


# TABULATION
<img width="720" height="1280" alt="image" src="https://github.com/user-attachments/assets/970c3009-f5cf-406c-a823-1357f8901c45" />


# CALCULATION
<img width="720" height="1280" alt="image" src="https://github.com/user-attachments/assets/5b276a10-d25a-426f-92f2-122a285bd66f" />
<img width="720" height="1280" alt="image" src="https://github.com/user-attachments/assets/771f7db4-0149-45a1-9dde-aaa989952a7a" />


# MODEL GRAPH
<img width="720" height="1280" alt="image" src="https://github.com/user-attachments/assets/d3dded83-039c-4f49-b3d1-57f1b1a53449" />

# RESULT
<img width="837" height="1280" alt="image" src="https://github.com/user-attachments/assets/20611783-575c-4852-ac5c-0e66cdfd2f6b" />

