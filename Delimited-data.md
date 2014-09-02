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
df["col4"] = ["me", "you", "me"]
belongings = df.groupby('col4').mean() # how much do each of us have?
belongings.to_csv("grouped_ex.csv", sep = ",", float_format = "%d", header = True, quoting = False)
```

When writing the grouped results to a csv file one can specify many different details. Here I chose the name, the delimiter, the way that floating point numbers should be formatted, that I wanted column names in the header and lastly that there should be no quotes around strings. Doing the same using only the python standard library would be much more typing and typically more error prone. It is a good idea to use higher level functions when you can, especially in the context of data analysis.

### R

Due to R's explicit focus on statistical computing it does a much better job at providing high-level tools for dealing with file reading and writing than Python's standard library. Suppose we want to read the file called `ex.csv`, do some manipulation and write the new data to another file:

```R
df <- read.csv("ex.csv", stringsAsFactors = FALSE) # set this to false to get useful string types
# do stuff
write.csv(df, "transformed_ex.csv", quote = FALSE, row.names = FALSE, col.names = TRUE)
```