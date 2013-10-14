I've chosen to discuss this very early on for two reasons: firstly, because I think that it is a major advantage to understand the importance and usage of version control in software development; and secondly, because it is new for many analysts who have not been trained as software developers. Adopting version control as part of your normal workflow as early as possible is crucial. All code should be managed by some version control system, whether it is a 100 line script that estimates a regression or a 10 000 line project that provides a full scale analytics dashboard. While there are other popular mainstream version control systems (like [mercurial](http://mercurial.selenic.com/) and [subversion](http://subversion.tigris.org/)) I will focus on [git](http://git-scm.com/).

### Git

Git is a distributed version control system. To follow and replicate the examples discussed in this wiki, you have to [download](http://git-scm.com/downloads) and install git on your computer and [sign up for github](https://github.com/). Once you have done this you can clone repository of this wiki and you will have a local copy of all the code in it.

explain what it is, and why a data analyst should care...

### A basic git workflow

I will cover only what I see as the bare essentials of git because it is already extremely well documented on the [official site](http://git-scm.com/doc) and there are many great books about it ([Pro Git](http://git-scm.com/book), for example).

committing, branching, project structure...

### Git aliases

```bash
alias gl='git log'
... more ...
```