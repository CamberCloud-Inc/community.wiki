# Running LAMMPS on Camber HPC

## Quick Start Recipe

### Interactive Run

1. **Load required modules:**
   ```bash
   spack load apptainer@1.3.4
   module load lammps
   ```

2. **Get example files (optional):**
   ```bash
   git clone git@github.com:CamberCloud-Inc/demos.git
   cd demos/30-applications/03-molecular_dynamics/lammps
   ```

3. **Run LAMMPS simulation:**
   ```bash
   lammps-run -in unbreakable.lmp
   ```
