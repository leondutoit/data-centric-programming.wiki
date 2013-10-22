### Background

[Vagrant](http://www.vagrantup.com/) allows you to easily create and destroy Linux [virtual machines](http://en.wikipedia.org/wiki/Virtual_machine). A vagrant VM will run on Oracle's [VirtualBox](https://www.virtualbox.org/). In Oracle's own words... 

"When we describe VirtualBox as a "virtualization" product, we refer to "full virtualization", that is, the particular kind of virtualization that allows an unmodified operating system with all of its installed software to run in a special environment, on top of your existing operating system. This environment, called a "virtual machine", is created by the virtualization software by intercepting access to certain hardware components and certain features. The physical computer is then usually called the "host", while the virtual machine is often called a "guest". Most of the guest code runs unmodified, directly on the host computer, and the guest operating system "thinks" it's running on real machine."

What is it good for? Just continue reading...

### A development environment

Programming and data analysis very rarely happens without collaboration. On countless occasions you will run into problems that cannot be solved without help. When that is the case, being able to reproduce the probelm will make finding the root cause much easier. Also, there is no guarantee that your collaborators will have the same hardware and software as you. On top of all that when you're working on something that will run on a server somewhere, you need to work in a way that makes your code easy to deploy. 

For all these reasons one should have a workflow that makes it easy to run programs in an environment that can be easily reproduced and controlled. Vagrant VMs is one way to accomplish this. You can adopt a workflow where while developing a program, you make sure it runs in the VM; then you can share the code, along with the VM with others. Additionally, it is much easier to set up custom VMs for different projects, and kill and replace them when needed. If you're going to run Linux VMs, and you should, then installing software will be a breeze compared to other operating systems.

### Usage in this wiki

The intention of this wiki is to give hands-on examples of working with data in a programmatic way. To make it easier to run the code, and replicate everything discussed in here, you can make use of the Vagrant VM that is included in the [data-centric-programming repo](https://github.com/leondutoit/data-centric-programming). The README contains instructions on how to install everything needed to fire up the VM, login and get started in your own Linux  machine. For the rest of the examples I will assume that you have this VM running.
