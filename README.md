# EXNO-6-DS-DATA VISUALIZATION USING SEABORN LIBRARY

# Aim:
  To Perform Data Visualization using seaborn python library for the given datas.

# EXPLANATION:
Data visualization is the graphical representation of information and data. By using visual elements like charts, graphs, and maps, data visualization tools provide an accessible way to see and understand trends, outliers, and patterns in data.

# Algorithm:
STEP 1:Include the necessary Library.

STEP 2:Read the given Data.

STEP 3:Apply data visualization techniques to identify the patterns of the data.

STEP 4:Apply the various data visualization tools wherever necessary.

STEP 5:Include Necessary parameters in each functions.

# Coding and Output:
```

# Step 1: Include the necessary libraries

import pandas as pd
import numpy as np
import matplotlib.pyplot as plt
import seaborn as sns

sns.set(style="whitegrid")

# Step 2: Read the dataset

df = sns.load_dataset("titanic")
print(df.head())

# Step 3: Visualize missing values

plt.figure(figsize=(8, 5))
sns.heatmap(df.isnull(), cbar=False, cmap='viridis', yticklabels=False)
plt.title("Missing Values Heatmap")
plt.show()
# Step 4: Countplot - Passenger Gender

plt.figure(figsize=(8, 5))
sns.countplot(data=df, x='sex', palette='pastel')
plt.title("Passenger Count by Gender")
plt.xlabel("Gender")
plt.ylabel("Count")
plt.show()

# Countplot - Passenger Class and Survival

plt.figure(figsize=(8, 5))
sns.countplot(data=df, x='survived', hue='class', palette='Set2')
plt.title("Survival Count by Passenger Class")
plt.xlabel("Survived (0 = No, 1 = Yes)")
plt.ylabel("Count")
plt.show()

# Step 5: Histogram - Age Distribution

plt.figure(figsize=(8, 5))
sns.histplot(data=df, x='age', bins=30, kde=True, color='skyblue')
plt.title("Age Distribution of Passengers")
plt.xlabel("Age")
plt.ylabel("Frequency")
plt.show()

# Step 6: Boxplot - Age across Passenger Classes

plt.figure(figsize=(8, 5))
sns.boxplot(data=df, x='pclass', y='age', palette='muted')
plt.title("Age Distribution across Passenger Classes")
plt.xlabel("Passenger Class")
plt.ylabel("Age")
plt.show()

# Step 7: Pairplot - Relationship between Features

sns.pairplot(
    df[['age', 'fare', 'pclass', 'survived']],
    hue='survived',
    palette='coolwarm'
)
plt.suptitle("Pairwise Relationships", y=1.02)
plt.show()

# Step 8: Correlation Heatmap

plt.figure(figsize=(10, 7))

corr_matrix = df.select_dtypes(include='number').corr()

sns.heatmap(
    corr_matrix,
    annot=True,
    cmap='Blues',
    linewidths=0.5
)

plt.title("Correlation Matrix Heatmap")
plt.show()


```
# output:

<img width="731" height="750" alt="Screenshot 2026-12-08 205850" src="https://github.com/user-attachments/assets/29c56501-a24f-4ac5-9828-65bff2732bb4" />


<img width="662" height="811" alt="Screenshot 2026-12-08 205907" src="https://github.com/user-attachments/assets/f5524310-634c-488f-a9b1-670b911276f2" />

<img width="663" height="817" alt="Screenshot 2026-12-08 205919" src="https://github.com/user-attachments/assets/9ea06b09-a0dc-4fbb-922e-6c72dbe1e604" />

<img width="685" height="632" alt="Screenshot 2026-12-08 205928" src="https://github.com/user-attachments/assets/be573120-5005-45a1-a5b2-815db365ae7e" />



<img width="762" height="560" alt="Screenshot 2026-12-08 205937" src="https://github.com/user-attachments/assets/7b0228ab-2410-4b5c-a220-c2b761c30def" />







# Result:

    Performing Data Visualization using seaborn python library was successfully completed
