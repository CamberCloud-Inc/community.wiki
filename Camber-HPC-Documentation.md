# Camber Slurm Offering – Work-in-Progress Overview (May 2025)

This document outlines the current status and future development goals for the Camber Slurm proof-of-concept (POC) cluster. It also serves as a space to collect requirements and address issues for enabling broader usage by collaborators and our advisors.

---

## Status of the Proof-of-Concept Cluster

- **Cluster URL:** `hpc.cambercloud.com`
- **Access:**  
  Login node access via:  
  `ssh user@hpc.cambercloud.com`

### Current Queues

- **`cpu-queue`**  
  General purpose CPU jobs  
  - Up to 20 `c5.4xl` instances  
  - Each with 16 vCPUs / 32 GB RAM

- **`mem-queue`**  
  High memory workloads  
  - Up to 20 on-demand `r6i.4xl` instances  
  - Each with 16 vCPUs / 128 GB RAM

- **`gpu-queue`**  
  NVIDIA GPU jobs  
  - Up to 20 on-demand `g4dn.4xl` instances  
  - Each with 16 vCPUs / 64 GB RAM  
  - 1 NVIDIA T4 GPU (16 GB VRAM, 320/2560 tensor/compute cores)

---

## User Management

### User Provisioning
- Script uploaded to S3 for provisioning
- Users can be added through a partially automated process
- Each user is provisioned with a home and scratch directory
- Cron job runs every 5 minutes for updates

### SSH Key Management

The Camber Cloud web portal provides a secure interface for managing SSH keys used to access the cluster. Users can generate new key pairs or add existing public keys through the portal.

### SSH Key Setup Process

1. **Option A: Generate New Key Pair**
   - Log in to the Camber Cloud web portal
   - Navigate to Profile > Security and Access > SSH Keys
   - Click "Generate New Key"
   - Download the private key file (.pem) immediately
     - IMPORTANT: This is your only chance to download the private key
   - The public key is automatically registered with the cluster

2. **Option B: Use Existing Key Pair**
   - First, ensure you have an existing SSH key pair on your machine
     ```bash
     # Generate using ED25519:
     ssh-keygen -t ed25519
     
     # Or using RSA:
     ssh-keygen -t rsa
     ```
   - Log in to the web portal
   - Click "Add new key"
   - Enter a descriptive name
   - Copy and paste the contents of your PUBLIC key file (*.pub)
     - For ED25519: `~/.ssh/id_ed25519.pub`
     - For RSA: `~/.ssh/id_rsa.pub`
   - Submit the form

3. **Connecting to the Cluster**
   ```bash
   # If using a generated key from Option A:
   ssh -i /path/to/downloaded/private-key.pem user@hpc.cambercloud.com

   # If using existing key from Option B:
   ssh -i ~/.ssh/id_ed25519 user@hpc.cambercloud.com  # for ED25519
   # or
   ssh -i ~/.ssh/id_rsa user@hpc.cambercloud.com      # for RSA
   ```

### Important Security Notes
- The private key MUST be kept secure on your local machine
- Only the public key should ever be uploaded to the portal
- You cannot access the cluster without the corresponding private key
- If you lose your private key, you'll need to generate a new key pair
- Supported key formats: ssh-ed25519 and ssh-rsa

### Storage

- `/camber/home/{username}/` — user home directory (backed by **EFS**)
- `/camber/home/{username}/scratch` — high-performance scratch space (backed by **Lustre**)
- Scratch has a limit but can be increased on request

---

## Modules

- System-wide software managed via **Spack**
- Module system uses **lmod**
- Spack is also available for single-user environments

---

## In-Progress Development

We are currently building a development cluster that will support:

- Integration with **Stash** for data access and management
- **Job monitoring** via the Camber app
- **Billing integration**

---

## Application Support and Build Guidance

We aim to support the following research applications and provide build scripts, configurations, and guidance.

### ChaNGA

- Add build scripts and instructions [see Quick Start](https://github.com/CamberCloud-Inc/internal/wiki/Quick-Start-for--ChaNGa-and-other-Charm-jobs)
- No modules needed -- default compilers all work
- Document known compatibility issues  
  - Example: `cpu-bind=none` and `cpus-per-task=1` (see wiki)
- Quick start:  
  [Quick Start Guide – ChaNGA](https://github.com/CamberCloud-Inc/internal/wiki/Quick-Start-for--ChaNGa-and-other-Charm-jobs)

### Athena

- Provide working example job scripts
- Setup for dependencies (MPI, HDF5, etc.)
- Document any Camber-specific optimizations

### AthenaK

- GPU-specific build instructions
- Queue usage recommendations
- Integration with job monitoring tools
- Note any performance issues

### Gadget4

- Multi-node build instructions
- Guidance on using scratch space efficiently
- Document any performance tips or benchmarks

### Gromacs

[instruction](https://github.com/CamberCloud-Inc/community/wiki/Running-Gromacs)


### LAMMPS

[Instructions for running LAMMPS](https://github.com/CamberCloud-Inc/community/wiki/Running-LAMMPS)

### OpenFOAM

[Instructions for running OpenFOAM](https://github.com/CamberCloud-Inc/community/wiki/Running-OpenFOAM.md)


---

### Miscellaneous

* Mail notifications are available

---

## Rollout Plan

1. Make POC cluster usable for supported codes
2. Onboard collaborators and students
3. Test features on `dev.hpc.cambercloud.com`
4. Merge development features into main cluster
5. Open offering to wider research community

---

## Other Issues

- What’s needed to make the offering ready for broader adoption?
- Are current node/queue sizes adequate for initial use?
- What additional system-wide modules should be installed?

---
