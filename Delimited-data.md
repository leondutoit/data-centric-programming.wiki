Delimited data is a catch-all term for data, usually stored in files, where observations belonging to different variables are identified by using a specific type of separator character. Common delimiters include: comma, tab, bar `|`, semi-colon. Working with such data files is extremely common and being comfortable with reading and writing such files is a must-have skill for doing data work. Both Python and R provide high-level and computationally efficient tools for doing this. Since `csv` (comma separated value) files are the most common I'll stick to those in the following examples. Suppose we have the following file called `ex.csv` with three columns and rows:

```csv
col1,col2,col3
1,4,6
2,90,1
27,77,90
```

Let's read this file, manipulate the data and write it to another file.

### Python 

Once again, the `pandas` library provides wonderful high-level tools for reading and writing from and to csv files. 

```python
import pandas as pd
df = pd.read_csv("ex.csv")
```

### R