### reading csv
```
y=pd.read_csv('path')
```
get first colomn data
```
print(df.iloc[:,1])
```
### get data from column name:
```
y=df['Outcome']
```

### remove colomn from data frame
```
x=df.drop('Outcome',axis=1)
```

