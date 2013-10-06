Documenting your analysis/project is essential for many reasons. Reading code is harder than reading plain language at best. The more help you provide for others (and yourself in the future) in understanding your code the better. Code is documented at many levels: project, module, class, script, and function for example.

# In general

At the project level - if the project consists of many classes and modules working together one typically describes what the application does and how it is structured. The [Hadoop project](http://hadoop.apache.org/), for example, is described at a high level on it's web page.

A module (aka package, library) like Python's [Flask](http://flask.pocoo.org/docs/) micro web framework, or R's open source implementation of the [Grammar of Graphics](http://www.amazon.com/The-Grammar-Graphics-Statistics-Computing/dp/0387245448), [ggplot2](http://ggplot2.org/) typically has a high level and a more detailed API documentation.

In object oriented programming, classes are collections of methods that work together in a common namespace. It is standard practice to provide documentation of the class and the methods within the class.

When the program you have written is composed of different functions and contained in one file or script one will document the script itself and also the individual functions. See, for example, the documentation of the [plot function](https://github.com/hadley/ggplot2/blob/master/R/plot.r) in ggplot2. 

# Python

A 'docstring' is defined as "[...] a string literal that occurs as the first statement in a module, function, class, or method definition" by [the official Python docstring guideline](http://www.python.org/dev/peps/pep-0257/). A docstring then, is the basic unit that describes code at different levels. 

As an example, consider a class with a method that transforms a SQL resultset into serialised JSON data:

```
"""An object that takes sql results and gives JSON back.
"""

class DataTransformer(object):


```

Discuss documentation generation - Sphinx.

# R

Hadley Wickham's Advanced R Programming wiki has a great section describing documentation of R code at all levels of [modules](http://adv-r.had.co.nz/Documenting-packages.html) and [functions](http://adv-r.had.co.nz/Documenting-functions.html). 

A basic example of function documentation would be:

```
#' Functions that wrap density plot with ggplot2
#'
#'

plot_data <- function(data) {
  ggplot(data, aes_string(x = x), environment=environment())
}

make_density <- function(plot_expression) {
  return (plot_expression + geom_density(alpha=0.8) + scale_x_log10())
}
```

Discuss roxygen2.
