# EXPERIMENT 3: Tumor Segmentation Using Thresholding and Region Growing

## AIM:
To segment a tumor-like region from a medical image using thresholding and region growing.

## INPUT:
A de-identified teaching medical image such as tumor_sample.png. It may be grayscale or RGB

## INPUT FILE/PARAMETERS:
File name/model: tumor_sample.png

## THEORY/PRINCIPLE:
Thresholding separates pixels by intensity. Region growing begins from a seed pixel and adds 
neighbouring pixels whose intensity is sufficiently similar. The two methods illustrate different 
approaches to image segmentation.

## PROCESSING FLOWCHART:
<img width="1051" height="267" alt="image" src="https://github.com/user-attachments/assets/83a0e290-b8ee-4cbb-9a98-c74c30667774" />


## PROCEDURE:
1. Read the image.
2. Convert the image to grayscale and normalize its intensity.
3. Apply smoothing to reduce noise.
4. Perform global thresholding followed by morphological operations to remove unwanted regions.
5. Select a seed point for region growing.
6. Perform four-connected region growing to segment the target region.
7. Display the threshold-based mask, region-growing mask and boundary overlay.
8. Calculate and compare the segmented areas.

## OBSERVATION:
1. Input file = tumor_sample.mat
2. Image dimensions = 256 x 256 pixels
3. Threshold value = 0.62
4. Region-growing threshold = 0.62
5. Seed point = (165, 110)

## INPUT:
## FIGURE 1 - ORIGINAL IMAGE
<img width="700" height="623" alt="EXP3_FIG1" src="https://github.com/user-attachments/assets/ba115886-9879-4846-a2e9-741cebd0903a" />


## FIGURE 2 - THRESHOLD SEGMENTATION
<img width="698" height="618" alt="EXP3_FIG2" src="https://github.com/user-attachments/assets/c787a500-1671-481d-91d8-5e99e57f2f2c" />


## FIGURE 3 - REGION GROWING
<img width="700" height="623" alt="EXP3_FIG3" src="https://github.com/user-attachments/assets/22053258-1065-41bb-8abe-1c868b8ce0f5" />


## FIGURE 4 - SEGMENTATION COMPARISON
<img width="692" height="473" alt="EXP3_FIG4" src="https://github.com/user-attachments/assets/7f180b9e-e076-431f-9576-2140b9020ff1" />


## FIGURE 5 -  SEGMENTATION OVERLAY
<img width="700" height="623" alt="EXP3_FIG5" src="https://github.com/user-attachments/assets/c2d51d16-e7df-4c1e-bd19-5e002d2866ee" />


## RESULT:
The experiment was performed successfully using MATLAB. The input was processed according to the 
stated method and the expected biomedical output was obtained.

## FINAL VALUE:
1. Thresholding segmented area = 1139 pixels
2. Region-growing segmented area = 1121 pixels
