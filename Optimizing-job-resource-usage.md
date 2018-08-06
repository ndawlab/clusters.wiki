When running batch jobs we're required to specify what and what amount of resources we want. The amount of resources we request effects how much priority our jobs get before they actually start running on the cluster. In times of heavy usage if 2 people submit jobs at the same time then the job with less resource requirements will typically get priority. Here are some tools to check how efficient your job was at using the amount of resources you requested. 

To check this you'll need to use the command `seff` along with a job id, but you need the job id of one of your jobs that has been completed. To get this information you can run: 

```bash
sacct --uid your_username | grep "COMPLETED"
```

that should print out some job ids then you can grab one and run: 

```bash
seff jobid_number
```

so here is an example: 

```bash
sacct --starttime 2018-07-01 --uid yaraujjo | grep "COMPLETED" # this showed me a list of jobids from which I picked one
seff 8303889
```
and this spit out: 

```
Job ID: 8303889
Cluster: spock
User/Group: yaraujjo/games
State: COMPLETED (exit code 0)
Cores: 1
CPU Utilized: 00:00:30
CPU Efficiency: 100.00% of 00:00:30 core-walltime
Job Wall-clock time: 00:00:30
Memory Utilized: 1.22 MB
Memory Efficiency: 0.03% of 4.00 GB
```

you'll need to do some testing with the adjustments, but if you're really pressed for time and need your jobs to run then the above could be helpful in that you'll adjust your resource request so that your job gets run, instead of that other user who is requesting 100+ GB per job. In general the less resources you request the faster you jobs starts running so even if you're not competing with someone else for large amounts of resources decreasing your requests might be beneficial w.r.t to everyone else.