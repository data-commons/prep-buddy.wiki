## Implemented Features

###Imputation - Fill in missing values

- Deletion: Remove records with missing values
- Dummy substitution: Replace missing values with a dummy value: e.g, unknown for categorical or 0 for numerical values.
- Mean substitution: If the missing data is numerical, replace the missing values with the mean.
- Frequent substitution: If the missing data is categorical, replace the missing values with the most frequent item
- Regression substitution: Use a regression method to replace missing values with regressed values.
- Classification based substitution for categorical variables

###Data Smoothing
- Moving average
- Weighted moving average

###Data Normalization
Data normalization re-scales numerical values to a specified range. Popular data normalization methods include:
- Min-Max Normalization: Linearly transform the data to a range, say between 0 and 1, where the min value is scaled to 0 and max value to 1.
- Z-score Normalization: Scale data based on mean and standard deviation: divide the difference between the data and the mean by the standard deviation.
- Decimal scaling: Scale the data by moving the decimal point of the attribute value.

###Data Transformation
- Merge columns
- Split columns
- De-duplication of rows

## Pending Features

###Data Transformation
- Append rows
- Append columns

###Blending different data sources
- Setup canonical taxonomy
- Matching tables/rules to match taxonomy elements to the individual datasets

###Outlier Detection
- Simple Box plot/IQR based outlier detection
    - 3 IQR - Extreme outliers
    - 1.5 IQR - Normal outliers
- Remove outlier rows