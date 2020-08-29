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