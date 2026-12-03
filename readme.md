## SmartQueue

A smarter clientside queueing system for the [Slurm Workload Manager](https://slurm.schedmd.com/overview.html).

1. Tracks the state and progress of all jobs, including finished jobs, so you never have to track them manually again.
2. Implements an internal queue which allows for partitioning of jobs, giving complete control over the queue when dealing with limited SLURM runners.
3. Automatically (and optionally) gathers relevant results using [TCMU](https://github.com/TheoChem-VU/TCMU). Only applies to [Amsterdam Modeling Suite](https://www.scm.com/amsterdam-modeling-suite/) jobs for now. 

Partitions:

- For dealing with limited runners per users, letting you decide which jobs are allowed to run without micromanaging the queue.
- By default, the script assumes 8 available runners and assigns each a partition. You can change the runner count in the script configuration. 
- You can change the partitions with the 'sqconfig' command, for example: 'sqconfig A A B'. This will reserve two runners for jobs with the partition 'A' and one with the partition 'B'. The other 5 runners can pick any job from the queue, you do not need to specify 'ALL'. Note that 'A' jobs can also run in 'ALL' partitions if the 'A' runners are full and it happens to be next. If there are no 'A' or 'B' jobs, those three runners will remain empty.
- Partitions affixed with a '+' will allow in any job if there are no jobs available from that specific partition. Essentially lets you priotize certain jobs without holding back your queue.
- Jobs with a partition affixed with '-' can only run in their exact partition slots. So a job with 'A-' can ONLY run in an 'A' slot, and nowhere else. 

Viewing results:

- Results are stored in the finished/ folder, in for example the corresponding .job .xyz files.
- Results are read by TCMU. If this fails, it will just report the job as finished. 
- Results are also printed to smartqueue.xlsx. Colums and rows can be moved freely. This can be used to rapidly export results to, for example, a personal bookkeeping system. This also acts as a history of all your jobs.

## Installation
Drop the SmartQueue folder in your root folder 

(Make sure you can access python3.11 from your installation)
```
python3.11 -m venv smartqueue/venv
source smartqueue/venv/bin/activate 
pip install -r smartqueue/requirements.txt
deactivate
```

Add the bashrc.txt contents to your .bashrc

Add the .bash_completion.d to your root folder so autocomplete works

Optionally, add the VSCode tasks for easier sqbatching if you use VSCode 

## Commands
sqbatch

- Usage: sqbatch <script_path> [node_partition A/B-/C/etc...] [display_name] [cwd]
- Submit a slurm job at script_path with an optional node_partition and an optional display_name
- Partitions affixed with '-' run only on that exact partition ('A-' only in 'A')
- Note that the cwd is automatically set to the folder that contains your run script, unlike regular sbatch. You can change this with the optional [cwd]

sqcancel

- Usage: sqcancel <job_id>
- Cancels a running job and marks it as finished
- To clear out finished jobs, either use sqclear <job_id> or just delete the _finished folder

sqconfig

- Usage: sqconfig [A/B+/ALL/...[ [A/B/ALL/...] ...
- Prints the current config, or updates the SmartQueue runner config
- The order in the sqconfig is also the order by which jobs are pulled from the queue
- Adding a '+' after the partition ('A+') will grab any job if there are no jobs for the 'A' partition, allowing you to prioritize jobs without potentially holding back the queue
- Jobs who have a '-' after their partition will ONLY run their exact partition (so a 'B-' job will only run on 'B' slots, not 'ALL' or 'A+')
- The amount of accepted partitions is dependent on the max_runners, which is defined in the queue_controller.py

sqclear

- Usage: sqclear <job_id>
- Clears a finished job from the finished queue
- You can also safely delete the .job files from the finished/ folder (or the entire folder) to bulk remove jobs

squpdate

- Check progress of every job, and submit new jobs if they are finished
- Jobs will automatically update themselves and pull in new jobs when they are finished,
- so you do not need to call this. However, jobs cancelled by time or not added by sqbatch will NOT
- pull in new jobs, meaning you might need to call this.
- Note that the below 'sq' commands will also update all jobs if a discrepency is noticed

sqhelp

- Explains basic functionality and all commands

sq

- Usage: sq [-a for all, -f for finished, -r for running and -q for queued jobs] [-s to not update]
- By default, shows all running and queued jobs
- Can show the running, queued and finished jobs
- Will internally call squpdate if a discrepency is noticed in running jobs. This can be supressed with -s
- Will import jobs not already handled by SmartQueue 

Convenient bash aliases:

a
- Show all jobs (running, queued and finished)

r
- Show all running jobs

f
- Show all finished job

q
- Show all queued jobs


## Technical details:

- A copy of the slurm input script is submitted (affixed with '_') with the instruction to call the queue_controller.py, which is how SmartQueue knows when to pull in new jobs. This means that cancelled jobs will not run this update, nor will jobs not submitted with sqbatch.
- All jobs are stored in either the queue/, running/ or finished/ folder. Editing, adding or deleting these manually is supported, with the exception of deleting or adding running jobs
- Everything is written in python without compilation. Feel free to change the queue_controller.py to suit your specific needs. PR's are welcome! 
