# Context
```Shell
$ conda env create -f environment.yml
```

# Error
```Shell
Failed to build pycocotools
Installing collected packages: wcwidth, traitlets, smmap, ptyprocess, pillow, parso, pygments, prompt-toolkit, pickleshare, pexpect, matplotlib-inline, jedi, importlib-metadata, gitdb, backcall, watchdog, toml, threadpoolctl, subprocess32, shortuuid, sentry-sdk, pydot, psutil, protobuf, promise, proglog, joblib, ipython, imageio-ffmpeg, humanize, humanfriendly, gitpython, docker-pycreds, configparser, colored, braceexpand, beartype, yapf, webdataset, wandb, ujson, terminaltables, tabulate, slurm-gpustat, shapely, scikit-learn, pygame, pycocotools, py-trees, pathtools, opencv-python, moviepy, ipdb, install, ephem, diskcache, dictor, addict
  Attempting uninstall: pillow
    Found existing installation: Pillow 9.0.1
    Uninstalling Pillow-9.0.1:
      Successfully uninstalled Pillow-9.0.1
  Attempting uninstall: importlib-metadata
    Found existing installation: importlib-metadata 4.11.4
    Uninstalling importlib-metadata-4.11.4:
      Successfully uninstalled importlib-metadata-4.11.4
  Attempting uninstall: protobuf
    Found existing installation: protobuf 3.17.2
    Uninstalling protobuf-3.17.2:
      Successfully uninstalled protobuf-3.17.2
  Attempting uninstall: joblib
    Found existing installation: joblib 1.3.0
    Uninstalling joblib-1.3.0:
      Successfully uninstalled joblib-1.3.0
    Running setup.py install for pycocotools: started
    Running setup.py install for pycocotools: finished with status 'error'

Pip subprocess error:
  ERROR: Command errored out with exit status 1:
   command: /home/ubuntu/anaconda3/envs/king/bin/python -u -c 'import io, os, sys, setuptools, tokenize; sys.argv[0] = '"'"'/tmp/pip-install-5n0hm3x3/pycocotools_be72ed1b1edf43d9bd53ca847ff43e2d/setup.py'"'"'; __file__='"'"'/tmp/pip-install-5n0hm3x3/pycocotools_be72ed1b1edf43d9bd53ca847ff43e2d/setup.py'"'"';f = getattr(tokenize, '"'"'open'"'"', open)(__file__) if os.path.exists(__file__) else io.StringIO('"'"'from setuptools import setup; setup()'"'"');code = f.read().replace('"'"'\r\n'"'"', '"'"'\n'"'"');f.close();exec(compile(code, __file__, '"'"'exec'"'"'))' bdist_wheel -d /tmp/pip-wheel-0d38a6ez
       cwd: /tmp/pip-install-5n0hm3x3/pycocotools_be72ed1b1edf43d9bd53ca847ff43e2d/
  Complete output (19 lines):
  running bdist_wheel
  running build
  running build_py
  creating build
  creating build/lib.linux-x86_64-3.7
  creating build/lib.linux-x86_64-3.7/pycocotools
  copying pycocotools/__init__.py -> build/lib.linux-x86_64-3.7/pycocotools
  copying pycocotools/mask.py -> build/lib.linux-x86_64-3.7/pycocotools
  copying pycocotools/coco.py -> build/lib.linux-x86_64-3.7/pycocotools
  copying pycocotools/cocoeval.py -> build/lib.linux-x86_64-3.7/pycocotools
  running build_ext
  skipping 'pycocotools/_mask.c' Cython extension (up-to-date)
  building 'pycocotools._mask' extension
  creating build/temp.linux-x86_64-3.7
  creating build/temp.linux-x86_64-3.7/common
  creating build/temp.linux-x86_64-3.7/pycocotools
  gcc -pthread -B /home/ubuntu/anaconda3/envs/king/compiler_compat -Wl,--sysroot=/ -Wsign-compare -DNDEBUG -g -fwrapv -O3 -Wall -Wstrict-prototypes -fPIC -I/home/ubuntu/anaconda3/envs/king/lib/python3.7/site-packages/numpy/core/include -I./common -I/home/ubuntu/anaconda3/envs/king/include/python3.7m -c ./common/maskApi.c -o build/temp.linux-x86_64-3.7/./common/maskApi.o -Wno-cpp -Wno-unused-function -std=c99
  unable to execute 'gcc': No such file or directory
  error: command 'gcc' failed with exit status 1
  ----------------------------------------
  ERROR: Failed building wheel for pycocotools
    ERROR: Command errored out with exit status 1:
     command: /home/ubuntu/anaconda3/envs/king/bin/python -u -c 'import io, os, sys, setuptools, tokenize; sys.argv[0] = '"'"'/tmp/pip-install-5n0hm3x3/pycocotools_be72ed1b1edf43d9bd53ca847ff43e2d/setup.py'"'"'; __file__='"'"'/tmp/pip-install-5n0hm3x3/pycocotools_be72ed1b1edf43d9bd53ca847ff43e2d/setup.py'"'"';f = getattr(tokenize, '"'"'open'"'"', open)(__file__) if os.path.exists(__file__) else io.StringIO('"'"'from setuptools import setup; setup()'"'"');code = f.read().replace('"'"'\r\n'"'"', '"'"'\n'"'"');f.close();exec(compile(code, __file__, '"'"'exec'"'"'))' install --record /tmp/pip-record-szv0glmd/install-record.txt --single-version-externally-managed --compile --install-headers /home/ubuntu/anaconda3/envs/king/include/python3.7m/pycocotools
         cwd: /tmp/pip-install-5n0hm3x3/pycocotools_be72ed1b1edf43d9bd53ca847ff43e2d/
    Complete output (19 lines):
    running install
    running build
    running build_py
    creating build
    creating build/lib.linux-x86_64-3.7
    creating build/lib.linux-x86_64-3.7/pycocotools
    copying pycocotools/__init__.py -> build/lib.linux-x86_64-3.7/pycocotools
    copying pycocotools/mask.py -> build/lib.linux-x86_64-3.7/pycocotools
    copying pycocotools/coco.py -> build/lib.linux-x86_64-3.7/pycocotools
    copying pycocotools/cocoeval.py -> build/lib.linux-x86_64-3.7/pycocotools
    running build_ext
    skipping 'pycocotools/_mask.c' Cython extension (up-to-date)
    building 'pycocotools._mask' extension
    creating build/temp.linux-x86_64-3.7
    creating build/temp.linux-x86_64-3.7/common
    creating build/temp.linux-x86_64-3.7/pycocotools
    gcc -pthread -B /home/ubuntu/anaconda3/envs/king/compiler_compat -Wl,--sysroot=/ -Wsign-compare -DNDEBUG -g -fwrapv -O3 -Wall -Wstrict-prototypes -fPIC -I/home/ubuntu/anaconda3/envs/king/lib/python3.7/site-packages/numpy/core/include -I./common -I/home/ubuntu/anaconda3/envs/king/include/python3.7m -c ./common/maskApi.c -o build/temp.linux-x86_64-3.7/./common/maskApi.o -Wno-cpp -Wno-unused-function -std=c99
    unable to execute 'gcc': No such file or directory
    error: command 'gcc' failed with exit status 1
    ----------------------------------------
ERROR: Command errored out with exit status 1: /home/ubuntu/anaconda3/envs/king/bin/python -u -c 'import io, os, sys, setuptools, tokenize; sys.argv[0] = '"'"'/tmp/pip-install-5n0hm3x3/pycocotools_be72ed1b1edf43d9bd53ca847ff43e2d/setup.py'"'"'; __file__='"'"'/tmp/pip-install-5n0hm3x3/pycocotools_be72ed1b1edf43d9bd53ca847ff43e2d/setup.py'"'"';f = getattr(tokenize, '"'"'open'"'"', open)(__file__) if os.path.exists(__file__) else io.StringIO('"'"'from setuptools import setup; setup()'"'"');code = f.read().replace('"'"'\r\n'"'"', '"'"'\n'"'"');f.close();exec(compile(code, __file__, '"'"'exec'"'"'))' install --record /tmp/pip-record-szv0glmd/install-record.txt --single-version-externally-managed --compile --install-headers /home/ubuntu/anaconda3/envs/king/include/python3.7m/pycocotools Check the logs for full command output.

failed

CondaEnvException: Pip failed
```

# Solution
```Shell
$ sudo apt-get update
$ sudo apt-get install gcc
```