It is very seldom that a project will use only the standard library of a programming language. The norm is rather to install extension packages into the environment and use the higher level functionality provided by them - like pandas in python and ggplot2 in R. It is also quite normal for projects to make use of several packages. 

As the project evolves and changes over time, more packages will be added. At the same time the packages that are used in the project might be updated with new features. And since the same code has to run in several places - on your own machine, on others' machines, on the build server, in staging and production - and possibly on different operating systems and/or different versions of the same operating system, package management quickly becomes an essential part of getting things done.  

This means that a big part of data centric programming is managing your packages along with your projects.

### Python

easy_install, pip and venv, conda

### R

own dependencies file, packrat

