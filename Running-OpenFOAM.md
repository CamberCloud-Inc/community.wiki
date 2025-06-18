# Running OpenFOAM on Camber HPC

## Quick Start Recipe

### Interactive Run

1. **Load required modules:**
   ```bash
   spack load apptainer@1.3.4
   module load openfoam
   ```

2. **Get example files (optional):**
   ```bash
   git clone git@github.com:CamberCloud-Inc/demos.git
   cd demos/30-applications/04-cfd/openfoam
   ```

3. **Run OpenFOAM simulation:**
   ```bash
   chmod +x Allrun; openfoam ./Allrun
   ```
