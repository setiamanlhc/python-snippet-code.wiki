
**Display data structure **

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

# Extract Dataframe with Null values
```python
df[ df['user_id'].isnull()]
```

Get statistic of your dataset.
```python
df.describe()
```

# Sort Dataframe
```python
df.sort_values(by=['col1', 'col2'], ascending=True)
```
# Using Groupby
```python
df.groupby(['col1']).sum()
df.groupby(['col1']).mean()
df.groupby(['col1']).median()
```

| Script        | Description   | 
| ------------- |:-------------:| 
| df['Category'].unique() |select distinct category | 
| df['Category'].nunique() |select count distinct category. <br>Return number of distinct records</br> |
| df['Category'].value_counts() |select Category and return total count of the category. Similar to <br>Select category,count(1) From superstore Group by category</br>  | 
| df['Category'].value_counts(normalize=True) * 100 <br>Output:</br><br>Office Supplies    60.296178</br><br>Furniture          21.222734</br><br>Technology         18.481089</br> | Get ratio of the category record | 
|  | | 
|  | | 

