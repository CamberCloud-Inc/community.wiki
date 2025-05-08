Problem:
A SLURM job running with ChaNGa failed with the following error:

“Multiple PEs assigned to same core. Set affinity options to correct or lower the number of threads.”

Root Cause: This occurred because multiple Processing Elements (PEs) were being bound to the same physical CPU core. Specifically, when using ++ppn 8 with srun, SLURM attempted to schedule 8 threads on a single node without properly spacing them across cores, causing contention.

In the absence of explicitly setting the number of nodes (--nodes) or tasks (--ntasks), SLURM may default to scheduling all tasks on a single node, which can lead to PE affinity issues, especially on hyperthreaded or oversubscribed systems.

Charm++ (used by ChaNGa) is strict about core binding and aborts if it detects oversubscription.

Resolution:
Correctly Specify Node and Task Distribution
#!/bin/bash
#SBATCH --job-name=“Test Case”
#SBATCH --partition=cpu-queue
#SBATCH --nodes=1
#SBATCH --ntasks-per-node=8
#SBATCH --time=48:00:00
#SBATCH --mail-type=BEGIN,END
#SBATCH --mail-user=<>

# Run ChaNGa
./ChaNGa ++ppn 8 cee.param

Conclusion:
The error was resolved by explicitly managing task and node allocations and disabling strict CPU affinity. For multi-node, multi-core HPC jobs using Charm++, careful handling of CPU binding and resource allocation is essential to avoid oversubscription and runtime aborts.