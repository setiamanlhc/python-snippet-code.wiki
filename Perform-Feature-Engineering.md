# Null Value operation

Drop all records with Null values and fill null value records with default value.
```python
df_clean = df.dropna()

df_clean2 = df.fillna(value='0')
```

# Create new column
Get average value of the column and fill it into Null Cell
```python
avg_score = df['marks'].mean()

df_clean3 = df.fillna(value=avg_score)

df_clean3.head()
```

# Concatenate and Merging
```python
SOURCE_ABC = '.\\demo\\class_ABC.csv'
SOURCE_DE = '.\\demo\\class_DE.csv'
SOURCE_TEACHERS = '.\\demo\\teachers.csv'

df_abc = pd.read_csv(SOURCE_ABC)
df_de = pd.read_csv(SOURCE_DE)
df_teachers = pd.read_csv(SOURCE_TEACHERS)

df_abcde = pd.concat([df_abc,df_de])
df_combined = pd.merge(df_abcde, df_teachers, how='left', on = 'class')
```
# Create new Column 

Using function
```python
def remove_teacher(row):
    name = row['teacher']
    name_token = name.split(' ')
    return name_token[1]
    
df_combined['teacher_new'] = df_combined.apply(remove_teacher, axis=1)
```

Using split function
```python
df[<col name 1>] , df[<col name 2>] = df[<col name to be splitted up>].str.split(<split token>,1).str
```


# Drop Column 
```python
df_combined = df_combined.drop(['teacher'], axis=1)

# Drop duplicate
df = df.drop_duplicates(subset = <list of column names>, keep = <'last' | 'first')
```


# Reorder or rename your Columns
```python
df = df[
    [
        <1st column name>,
        <2nd column name>,
        <3rd column name>,
        ...
    ]
]
```



