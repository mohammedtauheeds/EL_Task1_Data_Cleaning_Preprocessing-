\# Task 1: Data Cleaning \& Preprocessing



\## AI \& ML Internship – Elevate Labs



\### Objective



The objective of this task is to clean and preprocess raw data to make it suitable for Machine Learning models. The project demonstrates common data preprocessing techniques such as handling missing values, encoding categorical variables, feature scaling, and outlier detection.



\---



\## Dataset



\* \*\*Dataset:\*\* Titanic Dataset

\* \*\*Format:\*\* CSV

\* \*\*Records:\*\* 891

\* \*\*Target Variable:\*\* Survived



\---



\##Tools \& Libraries Used



\* Python

\* Pandas

\* NumPy

\* Matplotlib

\* Seaborn

\* Scikit-learn

\* Jupyter Notebook



\---



&#x20;Data Preprocessing Steps



\### 1. Imported the Dataset



\* Loaded the Titanic dataset using Pandas.

\* Explored the dataset using:



&#x20; \* `head()`

&#x20; \* `info()`

&#x20; \* `describe()`

&#x20; \* `shape`



\### 2. Handled Missing Values



\* Filled missing values in \*\*Age\*\* using the median.

\* Filled missing values in \*\*Embarked\*\* using the mode.

\* Dropped the \*\*Cabin\*\* column due to a large number of missing values.



\### 3. Encoded Categorical Variables



\* Converted \*\*Sex\*\* into numerical values using Label Encoding.

\* Converted \*\*Embarked\*\* into numerical values using Label Encoding.



\### 4. Feature Scaling



\* Applied \*\*StandardScaler\*\* to the following numerical columns:



&#x20; \* Age

&#x20; \* Fare



\### 5. Outlier Detection



\* Visualized outliers using boxplots.

\* Removed outliers from the \*\*Fare\*\* column using the IQR (Interquartile Range) method.



\### 6. Saved the Cleaned Dataset



\* Exported the cleaned dataset as `Titanic\_Cleaned.csv`.



\---



&#x20;Project Structure



```text

EL\_Task1\_Data\_Cleaning\_Preprocessing/

│

├── data/

│   ├── Titanic-Dataset.csv

│   └── Titanic\_Cleaned.csv

│

├── images/

│

├── Task1\_Data\_Cleaning.ipynb

│

├── README.md

│

└── requirements.txt

```



\---



&#x20;Outcome



After preprocessing:



\* Missing values were successfully handled.

\* Categorical variables were converted into numerical values.

\* Numerical features were standardized.

\* Outliers were visualized and reduced.

\* The cleaned dataset is ready for Machine Learning model development.



\---



&#x20;Author



\*\*Mohammed Tauheed\*\*



AI \& ML Intern – Elevate Labs



