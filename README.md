# SWYNEX Technologies – Modeling and Evaluation

## Task 3: Netflix Content Segmentation Using K-Means Clustering

### 1. Project Overview

This project was completed as part of my Data Science Internship at **SWYNEX Technologies**.

The objective of this task was to build a baseline machine learning model, evaluate its performance using suitable metrics, analyze the results, and discuss the limitations of the model.

For this project, I used the Netflix Movies and TV Shows dataset and implemented an unsupervised machine learning algorithm called **K-Means Clustering**.

### 2. Dataset Information

- **Dataset:** Netflix Movies and TV Shows
- **Source:** Kaggle
- **Original Records:** 8,807
- **Total Features:** 14
- **Format:** CSV

Dataset Source: https://www.kaggle.com/datasets/shivamb/netflix-shows

The dataset contains information about Netflix content, including titles, content types, release years, ratings, genres, countries, and descriptions.

### 3. Technologies and Libraries Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook
- VS Code
- Git and GitHub

### 4. Project Workflow

The following steps were performed:

1. Loaded the cleaned Netflix dataset prepared during Task 1.
2. Inspected the dataset and selected relevant features.
3. Performed feature engineering and handled missing values.
4. Standardized the release year.
5. Converted categorical variables into numerical representations.
6. Applied One-Hot Encoding for content type and ratings.
7. Applied Multi-Label Binarization for genre information.
8. Used the Elbow Method to analyze different cluster values.
9. Used Silhouette Score to compare cluster quality.
10. Trained the final K-Means model using three clusters.
11. Evaluated and visualized the clustering results.
12. Analyzed cluster characteristics and documented model limitations.

### 5. Machine Learning Algorithm

**K-Means Clustering**

K-Means is an unsupervised machine learning algorithm that groups similar data points into clusters based on their feature similarities.

For this project, the selected features were:

- Content Type
- Release Year
- Content Rating
- Genre Information

A total of 60 numerical features were generated during feature engineering.

The optimal number of clusters was selected as **K = 3**, based on the highest Silhouette Score among the tested values and the Elbow Method analysis.

### 6. Model Evaluation Results

The final K-Means model produced the following results:

| Evaluation Metric | Result |
|---|---:|
| Number of Clusters | 3 |
| Silhouette Score | 0.2180 |
| Davies-Bouldin Index | 1.6092 |
| Calinski-Harabasz Score | 2076.09 |
| Inertia | 24494.56 |

### 7. Cluster Analysis

The model identified three clusters containing all 8,807 Netflix records.

| Cluster | Total Titles | Movies | TV Shows |
|---|---:|---:|---:|
| Cluster 0 | 2,624 | 0 | 2,624 |
| Cluster 1 | 645 | 593 | 52 |
| Cluster 2 | 5,538 | 5,538 | 0 |

**Key Findings:**

- Cluster 0 mainly represents TV Shows, with International TV Shows, TV Dramas, and TV Comedies among its leading genres.
- Cluster 1
