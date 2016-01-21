import pandas as pd 

import numpy as np 

import matplotlib as plt 

`%pylab inline` for creating charts inline

`df = pd.read_csv("filename.csv")` For reading a CSV file using Pandas

`df.head(10)`  for top 10 rows of the dataset

`df.describe()`  describe() function would provide count, mean, standard deviation (std), min, quartiles and max in its output 

`df.columnName.value_Counts()` gives frequency distribution for categorical variables

`df.ApplicantIncome.hist(bins=50)` To plot a histogram

`df.boxplot(column='var1', by = 'var2')` To generate a box plot for var1 by var2

**Pivot Tables**
