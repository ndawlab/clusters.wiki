# Some debugging directions
Some problems that I've come across which can happen for various reasons that I know not of. This seems like a pretty common error 

```
Intel MKL FATAL ERROR: Cannot load libmkl_intel_thread.dylib.
```

if you arrive at this error for any reason try adding this to your `~/.bash_profile` if you're on a mac or to your  `~/.bashrc` if you're on a linux box. Open up the file and add this line: 

```bash
export LD_LIBRARY_PATH=$HOME/.julia/v0.6/Conda/deps/usr/lib
```

you'll have to get out of julia, re-source(e.g via the command `source ~/.bashrc` ) the file and start up julia again. 

### One script to rule them all
For some reason people have come across the issue that if they've been running julia in parallel then after they restart the julia kernel while in jupyter notebook the multiple processes don't die. They also remain even after they restart julia. Here's a script to kill all julia processes running, run it by typing `bash killjulia.sh` if you've named it `killjulia.sh`

```bash
#!/bin/bash

js=$(top -o -pid -l 1 | grep "julia" | awk '{print$1}')
for i in ${js[@]}; do kill ${i}; done
echo "all done"
```
