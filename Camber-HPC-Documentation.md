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

- Script uploaded to S3 for provisioning
- Users can be added through a partially automated process
- Each user is provisioned with a home and scratch directory
- Cron job runs every 5 minutes for updates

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
- **Web-based user management** for:
  - Self-managed user access
  - SSH key pair generation and uploads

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
