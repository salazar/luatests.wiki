This tutorial will cover how to get started with NetBSD kernel Lua. Let's get right into it.

I have uploaded two Vagrant boxes to Atlas; one of them with NetBSD7.0 and the other with -current (build 201604052050Z). 

If you do not already have a NetBSD machine, follow 1) and 2) to get a working NetBSD Vagrant machine.

####1. Install Vagrant####

- Debian-based GNU/Linux distros
  `$ sudo apt-get install vagrant`
- Arch Linux
  `$ sudo pacman -S vagrant`

####2. Set up your environment####  

`$ cd ~/ ; mkdir kernel-lua ; cd kernel-lua`  
`$ vagrant init salazar/netbsd-amd64-current; vagrant up --provider virtualbox`  

If all went well, you should now be able to `ssh` into your machine:

`$ vagrant ssh`  

####Checking out the NetBSD tree####  

I will upload a new version of the Vagrant box we used above that comes with a patched version of kernel Lua as well as `luactl`. For now, you are gonna need to patch and compile it yourself.  

So, assuming you checked out the NetBSD-current tree in `/usr/src` and this repository in `~/luatests`, do

`$ cd /usr/src`  
`$ patch -p0 < ~/luatests/kernel/patches/netbsd-lua.patch`  
`$ patch -p0 < ~/luatests/kernel/patches/luactl.patch`  

`netbsd-lua.patch` enables 

##### References #####

[1] https://atlas.hashicorp.com/salazar/