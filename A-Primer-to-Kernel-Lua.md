Let's get right into it.

First off, you are gonna need a working NetBSD 7.0 (or -current) machine. I have uploaded two Vagrant boxes to Atlas -- see [1]. Below I explain how to get one of them ready to go.

####Install Vagrant####

- Debian-based GNU/Linux distros: `$ sudo apt-get install vagrant`
- Arch Linux: `sudo pacman -S vagrant`

####Set up your environment####

`$ cd ~/ ; mkdir kernel-lua ; cd kernel-lua`  
`$ vagrant init salazar/netbsd-amd64-current; vagrant up --provider virtualbox`  

If all went well, you should now be able to `ssh` into your machine:

`$ vagrant ssh`  

##### References #####

[1] https://atlas.hashicorp.com/salazar/