# Context
```Shell
$ sudo ubuntu-drivers autoinstall
```

# Error
```Shell
FileNotFoundError: [Errno 2] No such file or directory: 'aplay'
```

# Solution
```Shell
$ sudo apt update
$ sudo apt-get install alsa-utils
```