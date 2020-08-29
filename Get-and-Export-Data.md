# Read Data from CSV
To use pandas library first you need to import into your Jupyter notebook. As pandas built on top of numpy, you shall import numpy first.

```python
import numpy as np
import pandas as pd
import seaborn as sns
```

Next is to import superstore dataset by using pandas read_csv function. read_csv only required one mandatory parameter, your CSV file name. If you CSV has different separator other then comma, you shall add 'sep' parameter to tell pandas to read your file correctly.

```python
df = pd.read_csv('Superstore.csv', sep=',')
```

# Loading sample data from Seaborn library
```python
iris = sns.load_dataset('iris')
```
# Export to CSV
```python
df.to_csv('mydata.csv')
```