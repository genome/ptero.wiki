####Install VirtualBox and Vagrant
> [VirtualBox](https://www.virtualbox.org/wiki/Downloads) 

> [Vagrant](http://www.vagrantup.com/downloads.html)
  
####Clone the PTero Github repo
The top-level repo contains submodules for each of the PTero services, common library code, and the perl SDK.
> ```
git clone https://github.com/genome/ptero.git
cd ptero;
git submodule update --init
```
 
####Launch the virtual machine
The `VagrantFile` in the base of the repo will launch a virtual machine that contains a **copy** of the current directory.  The **copying** only happens when the virtual machine is provisioned, and does not go in the other direction (from the vm back to the host machine), so any changes you make will only be on the virtual machine.  In addition to the PTero code, it will have installed all the packages you'll need to get started developing PTero. 
> ```
vagrant up;
vagrant ssh
```

You're now ready to run the tests, [here's how](https://github.com/genome/ptero/wiki/Running-Tests)