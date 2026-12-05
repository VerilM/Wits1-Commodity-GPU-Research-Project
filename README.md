# Scientific Computing on Commodity GPUs

**Team WITS-1, University of the Witwatersrand · Student Cluster Competition 2026**

This project checks whether an affordable consumer GPU can stand in for expensive data-centre hardware (such as the NVIDIA H200, about ZAR 900k) for scientific simulation. The main concern is the weak double-precision (FP64) performance of consumer cards.

📄 **[Research Paper](./Scientific_Computing_on_Commodity_GPUs.pdf)** · 🖼️ **[Poster](./Analysis_on_commodity_gpus.pdf)**

## Setup

| Component | Specification |
|---|---|
| CPU (baseline) | Intel Core i9-10850K (10 cores) |
| GPU | NVIDIA RTX 2060 (6 GB GDDR6, 336 GB/s, 1:32 FP64) |
| Software | Ubuntu 26.10, GCC 13.5.0, CUDA 12.6 |

**Workloads**
- **LAMMPS** (compute-bound): Lennard-Jones liquid melt, molecular dynamics
- **PyFR** (memory-bound): 2D Euler vortex, high-order CFD

## Results

| Workload | GPU FP64 | GPU Mixed | GPU FP32 |
|---|---|---|---|
| LAMMPS speedup vs CPU | 1.60× | 3.36× | 4.16× |
| PyFR speedup vs CPU | 1.04× | – | 1.42× |

In LAMMPS, the mixed-precision and FP32 runs ended within about 1.3 × 10⁻⁶ of the CPU FP64 reference energy.

## Conclusion

Commodity GPUs can give meaningful speedups for workloads that tolerate single or mixed precision, such as molecular dynamics. They gain very little on FP64-dependent codes, and high memory bandwidth alone did not make up for weak FP64 performance. They are a workable option for some applications, but they don't replace data-centre GPUs.

## Link to video
https://drive.google.com/file/d/1pUZJmF9HNLGE6Ub7XLsPeuv3pKaKK7I5/view?usp=sharing
## Team

Bradley Buys · Ntandoyenkosi Memela · Omolemo Molosiwa · Veril Modi

Based on a project proposal by Charles Crosby, Mfundo Mdwadube and Bryan Johnston.
