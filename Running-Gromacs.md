Run gromacs on cpu node

1. `git clone git@github.com:CamberCloud-Inc/demos.git`  
2. `git fetch origin gromacs`  
3. `git checkout gromacs`  
4. `cd ~/demos/30-applications/03-molecular_dynamics/gromacs`  
5. Create the SLURM script:  
   ```bash
   cat > run_sim.slurm << 'EOF'
   #!/bin/bash
   #SBATCH --job-name=sim_run
   #SBATCH --partition=cpu-queue
   #SBATCH --nodes=1
   #SBATCH --time=00:10:00
   #SBATCH --nodelist=cpu-queue-dy-c5x4-[1-20]
   #SBATCH --output=sim_run_%j.out
   #SBATCH --error=sim_run_%j.err

   spack load gromacs@2022.6

   srun bash sim.sh
   EOF
6. From `sim.sh` remove all occurrences of `-nb gpu` because we run on CPU only.
7. Submit the job: `sbatch ./run_sim.slurm`
