# boson-star-black-hole-head-on-data

Time-series data used for the figures in the article:

**Zhuan Ning**, *"Boson star-black hole binaries: Initial data and head-on collisions",* Physical Review D (2026)

Preprint: [arXiv:2604.15240](https://arxiv.org/abs/2604.15240)

DOI: [10.1103/9m6m-bvc6](https://doi.org/10.1103/9m6m-bvc6)

Each run directory contains the extracted Weyl-scalar modes `Weyl4_mode_lm.dat` for `l=2,3,4` at radii `R_ex=80,100,120,140`, together with the Noether charge, constraint norms, object trajectories, and other run diagnostics. Column definitions are given in the headers of the individual files.

## Fiducial setup

Unless indicated by a suffix, the runs use initial separation `d=40`, BS-centered conformal correction scale `R_fix=50` where applicable, Gamma-driver damping `eta=1`, computational-domain length of `512`, and `N=256` points across the coarsest level. The solitonic potential has scalar mass `mu=1` and `sigma_0=0.2`, in units with `hbar=c=G=1`. The three boson-star models are

| Label | Central amplitude | Mass |
|:---:|:---:|:---:|
| `H` | 0.17  | 0.7134 |
| `M` | 0.147 | 0.3609 |
| `L` | 0.1   | 0.2700 |

Here `q=M_A/M_B`; for a `BSBH` run this is `M_BS/M_BH`. Runs without an explicit BS-model label use `L` for `q038`, `M` for `q05`, and `H` for `q2` and `q2.64`.

## Run names

- `BSBH`, `BHBH`, and `BSBS` denote boson-star--black-hole, black-hole--black-hole, and boson-star--boson-star binaries.
- `q038`, `q05`, `q1`, `q2`, and `q2.64` denote mass ratios approximately 0.38, 0.5, 1, 2, and 2.64.
- `H`, `M`, and `L` denote the high-, medium-, and low-compactness BS models listed above.
- `-d20`, `-d60`, and `-d80` change the initial separation to 20, 60, and 80.
- `-plain` uses plain superposition without the BS-centered conformal correction.
- `-l` and `-h` use grids coarser and finer by a factor of two, respectively, than the fiducial resolution.
- `-R25` and `-R100` change the conformal-correction scale to `R_fix=25` and 100.
- `-eta0.5` and `-eta2` change the Gamma-driver damping to 0.5 and 2.
