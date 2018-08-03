If I have a matlab file I want to submit as a job to be run on spock, with the file looking like: 

```matlab
function job_sample

done =1;
fprintf('done is %d\n',done);

end
```

and I save the file to the path `/path/file.m`

as a minimal example, you can create a script, say you name it (you can name it) `run_mat.sh`, and it's full path is `/path/to/run_mat.sh` and inside it, it has the contents below: 

```bash
#!/bin/bash

#SBATCH --mem=4G
#SBATCH --time=01:00:00

matlab -nodesktop -nojvm -nodisplay -r /path/file.m
```
then you can submit it using this command: 

```bash
sbatch /path/to/run_mat.sh
```