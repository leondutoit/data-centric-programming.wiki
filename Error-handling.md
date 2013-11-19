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
