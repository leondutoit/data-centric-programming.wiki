I've chosen to discuss this very early on for two reasons: firstly, because I think that it is a major advantage to understand the importance and usage of version control in software development; and secondly, because it is new for many analysts who have not been trained as software developers. Adopting version control as part of your normal workflow as early as possible is crucial. All code should be managed by some version control system, whether it is a 100 line script that estimates a regression or a 10 000 line project that provides a full scale analytics dashboard. While there are other popular mainstream version control systems (like [mercurial](http://mercurial.selenic.com/) and [subversion](http://subversion.tigris.org/)) I will focus on [git](http://git-scm.com/).

### Git

Git is a distributed version control system. To follow and replicate the examples discussed in this wiki, you have to [download](http://git-scm.com/downloads) and install git on your computer and [sign up for github](https://github.com/). Once you have done this you can clone repository of this wiki and you will have a local copy of all the code in it.

Having a git repository for your code, rather than just having a directory with files, is like having a laboratory for your experiments versus a parking lot. Both will allow you to get work done, but one environment has been designed explicitly to help you focus on getting your work done, while the other is just enough to get by.

A repository is a database that keeps of track of the state of your files and directories over time - all the way down to each character change. You can move backward to the way things were a few weeks ago and then fast forward to the present state. You can create multiple versions side by side within the same repo - called branches. Changes to code are organised around commits - sets of changes that are applied to a repo over time. With git, anyone can get a repo and see all of this and contribute from anywhere. It really is like having a virtual laboratory.

### A basic workflow

I will cover only what I see as the bare essentials of git because it is already extremely well documented on the [official site](http://git-scm.com/doc) and there are many great books about it ([Pro Git](http://git-scm.com/book), for example).


### Typical project structure
 
branching, project structure...

### Git aliases

`log`, `status` and `branch` are some of the most common commands you will use in git. Having aliases to shorten the typing will prove very handy.

```bash
alias gl='git log'
alias gs='git status'
alias gb='git branch'
```