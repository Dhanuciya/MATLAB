# EXPERIMENT 4: DICOM Image Analysis

## AIM:
To read, visualize and quantitatively analyse a DICOM medical image using MATLAB.

## INPUT FILE/PARAMETERS:
File name/model: sample_ct.dcm

## THEORY/PRINCIPLE:
DICOM (Digital Imaging and Communications in Medicine) is a standard format used to store medical images along with acquisition and technical metadata. MATLAB functions such as `dicominfo` and `dicomread` are used to read the image information and pixel data.

For CT images, stored pixel values can be converted into Hounsfield Units (HU) using the rescale slope and intercept. Image normalization and windowing improve visualization, while Region of Interest (ROI) analysis calculates statistical parameters such as mean, standard deviation, minimum and maximum intensity values.

## PROCESSING FLOWCHART:
<img width="1036" height="257" alt="image" src="https://github.com/user-attachments/assets/1c7bb72a-ab43-4289-977f-d93dc174b092" />


## PROCEDURE
1. Load the DICOM file and read its metadata using `dicominfo`.
2. Display selected technical metadata such as modality, image dimensions and pixel spacing.
3. Read the image pixel array using `dicomread`.
4. Display the original and normalized DICOM images.
5. Convert stored pixel values into Hounsfield Units (HU) if rescale slope and intercept are available.
6. Apply an illustrative CT window for better image visualization.
7. Draw a Region of Interest (ROI) on the image.
8. Calculate ROI pixel count, mean, standard deviation, minimum and maximum values.

## OBSERVATIONS:
1. Image Modality = CT (depending on the input DICOM file)
2. Image Dimensions = As obtained from DICOM metadata
3. Slice Thickness / Pixel Spacing = As obtained from DICOM metadata
4. ROI Pixel Count = As obtained from MATLAB
5. ROI Mean and Standard Deviation = As obtained from MATLAB

## OUTPUT:

## FIGURE 1 - ORIGINAL DICOM IMAGE
<img width="345" height="274" alt="EXP4_FIG1" src="https://github.com/user-attachments/assets/2a29f664-9ce4-48a5-85f4-9fbaa9cc95f4" />


## FIGURE 2 - NORMALIZED DICOM IMAGE
<img width="341" height="275" alt="EXP4_FIG2" src="https://github.com/user-attachments/assets/62a68841-a4a1-41d0-b08a-7e45740366cd" />


## FIGURE 3 - WINDOWED CT IMAGE
<img width="345" height="274" alt="EXP4_FIG3" src="https://github.com/user-attachments/assets/df6e2dee-8528-463b-afac-781bc9d039f9" />


## FIGURE 4 - ROI ANALYSIS
<img width="372" height="300" alt="EXP4_FIG4" src="https://github.com/user-attachments/assets/68758eca-7fe1-443c-b734-b5e1df608aaf" />


## RESULT:
The experiment was performed successfully using MATLAB. The DICOM image was read and visualized, and its technical metadata was extracted. ROI analysis was performed to obtain statistical parameters such as mean, standard deviation, minimum and maximum intensity values.
