# Merging or Concatenate Datasets

```python
df = pd.concat([df1,df2,df3])
df = pd.merge(df1, df2, how='left', left_on = 'key1', right_on = 'key2')  #merge on left_on for df1, right_on for df2
df = pd.merge(df1, df2, how='inner', on=['key1', 'key2']) #merge on two keys
```

# Create a new Dataset using Scaler function

[StandardScaler](https://scikit-learn.org/stable/modules/preprocessing.html) will reduce the bias of data by transforming outlier to be more appropriate. Below example is using IRIS dataset. The features variable is used to hold numerical columns holding the list of columns from IRIS dataset except for 'species' column.

```python
from sklearn.preprocessing import StandardScaler

features = list(df.columns)
features.remove('species')
print(features)

# Instantiate the scaler (from the 'Recipe')
scaler_std = StandardScaler()

# Storing the standardized features into dff
dff = scaler_std.fit_transform(df[features])

#Create a new Dataframe
dff = pd.DataFrame(dff, columns=features)
```
# Using GroupBy

calculate average api_hi and api_lo from combination of active and cardio fields.
```python
df.groupby(['active','cardio'])[['ap_hi','ap_lo']].mean()
```
Group column is for reference only, it is not created from groupby function.
| Group | active | cardio | ap_hi| ap_lo|
| -----|-----|-----|-----|-----|
| 1 | no     | no     |  119.418 419| 78.232473     |
| 2 | no     | yes    |  132.217714| 84.076955| 
| 3 | yes    | no     |   119.235340| 78.094759|
| 4 | no     | yes    |  133.803466| 84.746746|

# Using Pivot Table
```python
df.pivot_table(values='ap_hi', index=['active', 'cardio'], columns='gender_label', aggfunc=['mean','min'])
```
![Output](https://github.com/setiamanlhc/python-snippet-code/blob/master/Pivot-ap_hi.PNG)


# Unpivot Table
Convert wide format data to long format data.
```python
df_long = df.melt(id_vars=['Channel_Label', 'Region_Label'], 
                  value_vars=['Fresh', 'Milk', 'Grocery', 'Frozen', 'Detergents_Paper', 'Delicassen'], 
                  var_name='product_type', 
                  value_name='sales')
```
![Output](https://github.com/setiamanlhc/python-snippet-code/blob/master/unpivot-melt.png)
# Creating Pair plot
Calculate average and minimum 'ap_hi' of male and female for the group of 'active' and 'cardio'.

```python
sns.pairplot(df,hue='TARGET CLASS',palette='coolwarm')
```