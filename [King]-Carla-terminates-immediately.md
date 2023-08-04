# Context
Execute carla

# Error
Carla terminates immediately on its own

# Solution
Install nvidia driver
```Shell
$ sudo apt update
$ sudo apt install ubuntu-drivers-common
$ sudo ubuntu-drivers autoinstall
$ sudo reboot
```