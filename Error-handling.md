When things go wrong on your own machine it is perfectly possible to investigate the cause because you have the error output in the Terminal. But what if your program is running on some server in the night and you can only investigate problems after the fact? When writing programs that work with data many things can go wrong that have nothing to do with the logical consistency of your code. One has to recognise this and develop a systematic strategy to deal with scenarios when code execution does not happen as planned.

### Defensive programming

Both Python and R are dynamically typed languages - the interpreter that parses the code you write figures out the data types before executing the code. Unlike statically typed languages like Java and C, you don't have to declare that some number is an integer or some function returns a double - the interpreter takes care of that for you. While this is one of the reasons why writing analytics code in these languages is so productive it can often be a source of error.

A good to deal with such sources of error (and also many others) is called defensive programming. Let's take an example where we have a function that needs to make sure that parameter inputs are of a specific type. Let's check out the Python example first.

```python
import math

def log_num(num, base):
    if num <= 0:
        return "Cannot log: ", num
    elif base == 10:
        return math.log(num, base)
    elif base == "e":
        return math.log(num)

```

The R implementation of this silly function is pretty much the same.

```r

log_num <- function(num, base) {
  if (num <= 0)
    paste('Cannot log:', num)
  else if (base == 10)
    log(num, base)
  else if (base == 'e')
    log(num)
}

```

Although the examples may be silly the general strategy proves very useful when working with dynamic languages. Of course, languages have built-in capabilities to deal with errors - this is called exception handling.

### Exception handling

Defensive programming can only take you so far. Programs can fail in unexpected ways and programming languages have built-in capabailities for dealing with such failures. In general this is called exception handling. When something happens that should not - like a function that expects a value gets nothing instead, then the execution of the program will throw an exception to the caller of the function. Many times this can cause an entire program to halt.

But not all program failures are equal. If you can write your program in a way that when it fails it provides helpful information to someone inspecting the failure, then you've come a long way. This means that one should use exceptions to provide helpful error messages so that people can figure out what went wrong and fix it. This becomes especially helppful as programs grow larger and as complexity increases.

### Python

Let's look at how we can use Python's exception handling mechanisms to provide helpful messages when we try to read data from a csv file into memory.

```python

import pandas as pd

def get_data_from_file(filename):
    """Read data from csv file into pandas DataFrame.
    :param filename: string for file to read
    """
    try:
        data = pd.read_csv(filename)
        return data
    except IOError as e:
        print "Could not read - file: %s not found" % filename
    finally:
        print "Pandas tried to get the data for %s, hope it worked :)" % filename

data = get_data_from_file('my_data_file.csv')
print data.head()

```

### R

A typical program in the data science world would be a script that gets new data from some external source, does some transformation of the data and then stores the results in some form somewhere else. Whenever networking is involved such programs can fail because databases may be temporarily unavailable or because of some other unrelated network issue.

Imagine we had a function as part of our data pipeline that removed outliers from a data frame. But also imagine that this data frame was fetched from a remote database and that we had to deal with the possibility that the database would be unavailable at the time of calling the function. Let;s look at one way to use R's exception handling to deal with this in a graceful way.

```r

#' Filter outliers from a data frame
#'
#' This function removes unwanted observations from a data frame.
#'
#' @param df data frame
#'

filter_outliers <- function(df) {
  func_and_param <- length(as.list(match.call()))
  if (func_and_param == 1) {
    df <- get_backup_from_db()
  }
  tryCatch(
    subset(df, df$target_column < 1000),
    error = function(c) { message(paste('Critical problem -', c)) },
    warning = function(c) { message(paste('Non-critical problem -', c)) },
    message = function(c) { message(conditionMessage(c)) },
    finally = cleanup_local_disk()
  )
}

```


