# Data Query
The query is based on Tableau Global Superstore dataset.

To use pandas library first you need to import into your Jupyter notebook. As pandas built on top of numpy, you shall import numpy first.

```python
import numpy as np
import pandas as pd
```

Next is to import superstore dataset by using pandas read_csv function. read_csv only required one mandatory parameter, your CSV file name. If you CSV has different separator other then comma, you shall add 'sep' parameter to tell pandas to read your file correctly.

```python
df = pd.read_csv('Superstore.csv', sep=',')
```

Wait before you go the query you need to understand your data first. Here some useful function to understand your data.

**Display structure of your dataset**

```python
df.info()
```

**Display all the columns in the list**
This list of columns will be useful for you to copy and paste to select part of columns instead of typing one by one.
```python
df.columns
```
output of the df.columns from superstore dataset.
```python
Index(['Row ID', 'Order ID', 'Order Date', 'Ship Date', 'Ship Mode',
       'Customer ID', 'Customer Name', 'Segment', 'Country/Region', 'City',
       'State', 'Postal Code', 'Region', 'Product ID', 'Category',
       'Sub-Category', 'Product Name', 'Sales', 'Quantity', 'Discount',
       'Profit'],
      dtype='object')
```

```python
df.describe()
```
Display the top 6 records. This is like select using LIMIT n in postgres or select TOP n in T-SQL
```python
df.head(6)
```

Display the last 10 records. 

```python
df.tail(10)
```

Display random sampling of 10 records.
```python
df.sample(10)
```

Get statistic of your dataset.
```python
df.describe()
```

| Script        | Description   | 
| ------------- |:-------------:| 
| df['Category'].unique() |select distinct category | 
| df['Category'].nunique() |select count distinct category. <br>Return number of distinct records</br> |
| df['Category'].value_counts() |select Category and return total count of the category. Similar to <br>Select category,count(1) From superstore Group by category</br>  | 
| df['Category'].value_counts(normalize=True) * 100 <br>Output:</br><br>Office Supplies    60.296178</br><br>Furniture          21.222734</br><br>Technology         18.481089</br> | Get ratio of the category record | 
|  | | 
|  | | 


# Data Manipulation
