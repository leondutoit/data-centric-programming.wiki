The decision to discuss documentation right before testing is intentional. Just like documentation, testing is   a crucial part of making your code more understandable to others. Having tests for your code is non negotiable. But what exactly are tests? What types of tests are there? And why is it non negotiable?

### General types

Before I wrote my first code test the only other place where I had encountered anything similar was statistics and econometrics. There one would typically use tests to ensure that models are not junk, that coefficients can be trusted and so on. Code tests are slightly different though: they are more deterministic. In general a test is a way to check that a part of your code, or the code in its entirety functions as you expect it to. That means that to write a test you have to specify how code should function.

One can do this specification at different levels. If you are testing the expected behaviour of a function then the tests you write are called [unit tests](http://en.wikipedia.org/wiki/Unit_testing). If you are testing the functioning of an application as a whole, or of your application with external components, it is typically called [integration testing](http://en.wikipedia.org/wiki/Integration_testing). Good maintainable code should have solid unit and integration test coverage. 

### Benefits of testing

Testing is a huge subject with many different aspects. So huge that some even claim that one should write tests before writing the code that it tests. Others try to organise the entire development process around testing - often called [test driven development or TDD](http://en.wikipedia.org/wiki/Test-driven_development). In any case, here is a short list of some of the main benefits of writing tests (I'm sure one can add more):

* builds confidence in code base
* helps you and others understand what the code does
* makes the code easier to maintain over time
* clarifies the purpose of units of code
* encourage writing testable code, which is often easier to understand
* gets you thinking about what exactly you are trying to do

When I see new code I often read the tests first, just to see how it is supposed to function before I try and understand how it actually works. Any sane software company will also have high standards that require code to have solid test coverage before accepting new code. So learning to write tests as a part of what you're doing, rather than as a nice-to-have after though is essential.

### Unit testing in Python

The [unittest](http://docs.python.org/2/library/unittest.html) framework is included in the standard library and for many purposes will be good enough. Other like to use [nose](http://nose.readthedocs.org/en/latest/) which is a wrapper and extension of unittest - some may say it is simpler to write tests with nose. Both are good.

examples...

### Unit testing in R

Writing unit tests with [testthat](https://github.com/hadley/testthat) is wonderful.

examples...
