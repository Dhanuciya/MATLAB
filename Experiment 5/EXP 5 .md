# Experiment 5: DISEASE CLASSIFICATION

## AIM :
To classify biomedical observations into disease classes using supervised machine learning.

## INPUT :
A CSV dataset with rows as samples, numerical biomedical predictors and one categorical class column named Disease. Example: biomedical_dataset.csv.

## INPUT FILE / PARAMETERS :
Dataset / classifier: biomedical_dataset.csv / Decision Tree Classifier.

## THEORY / PRINCIPLE :
Biomedical classification uses measured features to predict predefined classes. This experiment demonstrates data cleaning, missing-value imputation, train/test separation, decision-tree training, prediction and performance evaluation.

## PROCESSING FLOWCHART :
<img width="880" height="302" alt="Screenshot 2026-11-30 105823" src="https://github.com/user-attachments/assets/ebf971d6-dc71-456a-869f-db93ccb3d785" />


## PROCEDURE :
1.Load and inspect the dataset.
2.Separate the disease label from predictors.
3.Select numerical predictors.
4.Input missing values using the median.
5.Partition data into training and test sets.
6.Train a decision tree.
7.Predict the test set.
8.Calculate accuracy and class-wise metrics.
9.Display the confusion matrix and tree.

## OUTPUT:
## FIGURE 1: Classification Tree Viewer
<img width="972" height="471" alt="image" src="https://github.com/user-attachments/assets/5631508b-c055-4b88-8420-ccb6b32e746c" />

## FIGURE 2: Disease classification Confusion Matrix
<img width="672" height="583" alt="image" src="https://github.com/user-attachments/assets/dd83e5be-123a-4786-908f-982243de8c7b" />

## FIGURE 3: Trained Decision Tree
<img width="677" height="587" alt="image" src="https://github.com/user-attachments/assets/351ba96d-e0db-4b50-abaf-73bdbcb7f81a" />

## FIGURE 4: Biomedical Feature Distributions
<img width="690" height="593" alt="image" src="https://github.com/user-attachments/assets/c9304619-ceb4-495d-80fd-f508bd95ed42" />

## RESULT 
The experiment was performed successfully using MATLAB. The input was processed according to the stated method and the expected biomedical output was obtained.
