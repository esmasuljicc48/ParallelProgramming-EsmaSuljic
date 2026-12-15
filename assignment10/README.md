# ASSIGNMENT 10 - Batch schedulers 

## My machine and numbers
I ran everything in an Ubuntu VM in VirtualBox.
Hostname: `esma-VirtualBox` (from the command `hostname`)
Threads: 4 (from `nproc` and from `sudo slurmd -C` that printed `CPUs=4 Boards=1 SocketsPerBoard=1 CoresPerSocket=4 ThreadsPerCore=1 RealMemory=3379`)
I used 4 as the number of CPUs in the scripts because that is the maximum my VM has.


## Lines I changed

### slurm.conf
- `SlurmctldHost=hajro-ThinkPad-Yoga-460` changed to `SlurmctldHost=esma-VirtualBox`
- `NodeName=hajro-ThinkPad-Yoga-460 CPUs=4 Boards=1 SocketsPerBoard=1 CoresPerSocket=2 ThreadsPerCore=2 RealMemory=7825` changed to 
`NodeName=esma-VirtualBox CPUs=4 Boards=1 SocketsPerBoard=1 CoresPerSocket=4 ThreadsPerCore=1 RealMemory=3379`
- `PartitionName=debug Nodes=hajro-ThinkPad-Yoga-460 ...` changed to `PartitionName=debug Nodes=esma-VirtualBox ...`
New line I added: `SlurmUser=slurm`
I added `SlurmUser=slurm` because without it `slurmctld` didn't start. The log said: `fatal: Running user ID does not match the SlurmUser`. After adding the line it 
started.

### compute.sh
- `#SBATCH -n 1` changed to `#SBATCH -n 4`
The script always starts 4 `bc` workers, so I requested 4 CPUs to match that.

### overload.sh
- `#SBATCH -n 1` changed to `#SBATCH -n 4`
- `echo "Requested: 1 CPUs"` changed to `echo "Requested: 4 CPUs"`
- `echo "Running stress on 1 cores"` changed to `echo "Running stress on 4 cores"`
- `stress --cpu 1 --timeout 60s` changed to `stress --cpu 4 --timeout 60s`


## compute.sh results
I submitted compute.sh 4 times with `sbatch`.
squeue screenshot: [compute-squeue](compute-squeue.png)
top screenshot: [compute-top](compute-top.png)
The squeue screenshot shows one job running (`R`) and the other jobs waiting (`PD`). The top screenshot shows the `bc` processes and the CPUs busy.


## overload.sh - why I could not run the test
When I ran `sbatch overload.sh` with 4 threads, the VM froze and I could not use it. The VM clock stopped while the Windows clock kept going. I had to wait until it
came back, so I could not take the top and squeue screenshots.
The output file shows what happened. The job says `successful run completed in 521s` even though the timeout was 60s and then Slurm cancelled it because of the 2 min
time limit. 
This happened because the VM was frozen, not because the script was wrong.
I think this happened because all 4 CPUs were fully used so nothing else was left for the system.
- Output file: [overload_20.out](overload_20.out)
- Output file: [overload_21.out](overload_21.out)
Because of this I didn't run salloc with 4 threads.


## What would happen without the batch scheduler
I did not run this so this is just what I expect and not something I measured.

If I run stress `--cpu 4 --timeout 60s` in two terminals at the same time, there would be 8 workers on 4 CPUs.
Without Slurm, both tests start immediately and with Slurm the second job waits until the first one is finished.
Without Slurm, each worker gets about half a CPU instead of a full CPU.
The system gets slower, because there is no free CPU left for anything else. My VM froze with only 4 workers, so I believe with 8 it would be even worse.
Both jobs would finish after about 60 seconds, because the timeout is by time and not by amount of work. 
Without Slurm, each one would do only about half of the work, because it only had half of the CPU. With Slurm each job gets the full CPUs it asked for, one 
after another.
