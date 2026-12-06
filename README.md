# Human Activity Recognition Using K-Means Clustering

## Project Overview
This project applies the K-Means clustering algorithm to the Human Activity Recognition dataset to identify patterns in human physical activities using smartphone sensor data.

The main objective is to group similar activity patterns without using the original activity labels during model training.

## Dataset Information
- Dataset: Human Activity Recognition Using Smartphones
- Source: UCI Machine Learning Repository
- Total Observations: 10,299
- Total Features: 561
- Original Activity Classes: 6

## Activities
1. WALKING
2. WALKING_UPSTAIRS
3. WALKING_DOWNSTAIRS
4. SITTING
5. STANDING
6. LAYING

## Tools and Libraries
- Python
- Pandas
- NumPy
- Matplotlib
- Scikit-learn
- KneeLocator
- Jupyter Notebook

## Project Workflow
1. Dataset Loading
2. Data Exploration and Understanding
3. Data Cleaning and Validation
4. Feature Analysis
5. Elbow Method for Optimal K Selection
6. K-Means Model Training
7. Model Evaluation
8. Cluster Distribution Analysis
9. Cluster Interpretation

## Model Details
- Algorithm: K-Means Clustering
- Number of Clusters (K): 2
- Initialization: K-Means++
- Random State: 42

## Model Evaluation
- Inertia (WCSS): 240750.85
- Silhouette Score: 0.4811
- Davies-Bouldin Index: 0.8440
- Calinski-Harabasz Score: 13589.03

## Cluster Interpretation
- Cluster 0: Static Activities (LAYING, SITTING, STANDING)
- Cluster 1: Movement Activities (WALKING, WALKING_UPSTAIRS, WALKING_DOWNSTAIRS)

## Conclusion
The K-Means clustering algorithm successfully identified two meaningful groups of human activities based on smartphone sensor data.

The model separated static activities from movement-based activities without using the original activity labels during training.

## Project Files
- Jupyter Notebook containing the complete analysis and model implementation.
- X_train.txt and X_test.txt: Feature datasets.
- y_train.txt and y_test.txt: Original activity labels used for cluster interpretation.
- features.txt: Feature names.
- activity_labels.txt: Activity codes and their corresponding names.

## Note
The original activity labels were used only for cluster interpretation and were not used during K-Means model training.

## Dataset Source

Dataset: Human Activity Recognition Using Smartphones

Source: UCI Machine Learning Repository

Download Link: https://archive.ics.uci.edu/dataset/240/human+activity+recognition+using+smartphones

Note: The large X_train and X_test files are not included in this repository due to file size limitations. Please download the original dataset from the above source.
