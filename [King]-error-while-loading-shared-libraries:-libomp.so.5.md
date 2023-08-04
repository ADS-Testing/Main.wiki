# Context
```Shell
$ carla_server/CarlaUE4.sh --world-port=2000
```

# Error
```Shell
/home/ubuntu/king/carla_server/CarlaUE4/Binaries/Linux/CarlaUE4-Linux-Shipping: error while loading shared libraries: libomp.so.5: cannot open shared object file: No such file or directory
```

# Solution
```Shell
$ sudo apt-get update 
$ sudo apt-get install libomp5
```