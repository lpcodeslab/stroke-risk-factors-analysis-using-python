# stroke-risk-factors-analysis-using-python
An exploratory data analysis (EDA) project using Python to investigate stroke-related risk factors, demographic characteristics, health conditions, and lifestyle patterns through data cleaning, statistical analysis, and visualizations.

# Data Pre-Processing

# Step 1: Import required libraries
import pandas as pd  
import numpy as np  
import matplotlib.pyplot as plt  
import seaborn as sns

# Step 2: Load the Excel dataset
df = pd.read_excel(r"C:\Users\Lakshmi priya\Desktop\stroke_dataset.csv.xlsx")  
df

# Step 3: Display the first 5 rows
print("FIRST 5 ROWS OF THE DATASET")  
print(df.head())

# Step 4: Display the last 5 rows
print("\nLAST 5 ROWS OF THE DATASET")  
print(df.tail())

# Step 5: Display dataset dimensions
print("\nDATASET DIMENSIONS")  
print("Number of Rows:", df.shape[0])  
print("Number of Columns:", df.shape[1])

# Step 6: Display column names
print("\nCOLUMN NAMES")  
print(df.columns.tolist())

# Step 7: Display dataset information
print("\nDATASET INFORMATION")  
df.info()

# Step 8: Generate descriptive statistics
print("\nDESCRIPTIVE STATISTICS")  
print(df.describe())

# Step 9: Generate descriptive statistics for all columns
print("\nDESCRIPTIVE STATISTICS (INCLUDING CATEGORICAL FEATURES)")  
print(df.describe(include="all"))

# Step 10: Check duplicate records
print("\nNUMBER OF DUPLICATE ROWS")  
print(df.duplicated().sum())

# Step 11: Check unique values in each column
print("\nUNIQUE VALUES IN EACH COLUMN")  
print(df.nunique())

# Step 12: Check missing values
print("\nMISSING VALUES IN EACH COLUMN")  
print(df.isnull().sum())

# Step 13: Display data types of each column
print("\nDATA TYPES")  
print(df.dtypes)

# Step 14: Correcting data types

binary_columns = [
    'hypertension',
    'high_cholesterol',
    'congestive_heart_failure',
    'coronary_heart_disease',
    'angina',
    'heart_attack',
    'cancer',
    'thyroid_problem',
    'liver_condition',
    'kidney_disease'
]  

for col in binary_columns:
    df[col] = df[col].astype('Int64')  

print("\nDATA TYPES")  
print(df.dtypes)

# Step 15: Fill missing values

# Fill missing numerical values using median
numerical_columns = df.select_dtypes(
    include=['int64', 'Int64', 'float64']
).columns  

for col in numerical_columns:
    if df[col].isnull().sum() > 0:
        df[col] = df[col].fillna(df[col].median())


# Fill missing categorical values using mode
categorical_columns = df.select_dtypes(
    include=['string']
).columns

for col in categorical_columns:
    if df[col].isnull().sum() > 0:
        mode_values = df[col].mode()

        if not mode_values.empty:
            df[col] = df[col].fillna(mode_values.iloc[0])


# Check missing values
print("\nMISSING VALUES IN EACH COLUMN")
print(df.isnull().sum())

print("\nTOTAL MISSING VALUES:")
print(df.isnull().sum().sum())

# Replace missing sleep_bedtime values with 'Unknown'
df['sleep_bedtime'] = df['sleep_bedtime'].fillna('Unknown')

# Check missing values
print("Missing sleep_bedtime:",
      df['sleep_bedtime'].isnull().sum())

# Step 16: Change column names
df.columns = [
    'SEQN', 'Gender', 'Age', 'Race', 'Weight Kg',
    'Height Cm', 'BMI', 'BMI Category', 'Education',
    'Marital Status', 'Employment Status', 'Diabetes',
    'Hypertension', 'High Cholesterol',
    'Congestive Heart Failure', 'Coronary Heart Disease',
    'Angina', 'Heart Attack', 'Cancer', 'Thyroid Problem',
    'Liver Condition', 'Kidney Disease',
    'Sleep Duration Hours', 'Sleep Bedtime',
    'Smoking Status', 'Alcohol Frequency', 'Stroke'
]

# Verify changes
print(df.columns)

# Display updated dataset
display(df)

# Step 17: Display complete cleaned dataset
pd.set_option('display.max_rows', None)  
pd.set_option('display.max_columns', None)  
pd.set_option('display.width', None)  

print("COMPLETE CLEANED DATASET")  
display(df)
