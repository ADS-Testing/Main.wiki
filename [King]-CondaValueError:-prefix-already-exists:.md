# Context
```Shell
$ conda env create -f environment.yml
```

# Error
```Shell
CondaValueError: prefix already exists: /home/ubuntu/anaconda3/envs/king
```

# Solution
```Shell
$ conda env remove -n king
```