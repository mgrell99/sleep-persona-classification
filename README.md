# Sleep Persona Classification

This project explores sleep behavior using clustering techniques to identify distinct sleep "personas" based on smartwatch tracking data.

## Objective

To classify individuals into sleep-type clusters (personas) using unsupervised learning methods, and analyze patterns related to sleep duration, deep sleep, and tiredness.

## Dataset

- Source: Public sleep dataset from [Kaggle](https://www.kaggle.com/datasets/danagerous/sleep-data)
- Features include: total sleep time, deep sleep, REM, time in bed, perceived tiredness, and activity level.

## Methods

- Data preprocessing and normalization using `StandardScaler`
- Clustering with `Agglomerative Clustering` (Ward linkage)
- Evaluation using Silhouette Score
- Dimensionality reduction with `PCA` for visualization

## Tools & Technologies

- Python  
- pandas, NumPy  
- scikit-learn (clustering, evaluation)  
- matplotlib, seaborn (visualization)

## Key Findings

- 3 sleep personas were identified based on cluster analysis.
- Some personas showed consistent tiredness despite long sleep duration.
- The clustering reveals behavioral differences that may inform sleep hygiene improvements.

## Visualizations

PCA plots were used to represent high-dimensional clustering results in 2D, enabling better interpretation of the clusters.


## Notes

This project was completed as part of a university course in the Data Science master's program and focuses on unsupervised learning, cluster evaluation, and interpretation of real-world health data.


