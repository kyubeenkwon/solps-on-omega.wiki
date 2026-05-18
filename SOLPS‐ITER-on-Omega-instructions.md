This wiki is intended to provide guidance on using the central SOLPS-ITER installations on the Omega cluster at General Atomics.
Please get in touch with kwonk@fusion.gat.com if you would like to contribute to this wiki for everyone.

## Code list and status
List of SOLPS-ITER codes using a central installation, except `solps-iter_wg_workflow_nov2025`, in `/fusion/projects/codes/solps/SOLPS-ITER/public_code`:
| Code | Source | Branch | Compile status | Remarks |
|-------|-------|-------|-------|-------|
| solps-iter_3.0.9_aug2025 | [GIT](https://git.iter.org/projects/BND/repos/solps-iter) | master | ✅ (2026-05-15) | The last v.3.0.9 master in the ITER GIT repository |
| **solps-iter_3.0.10_apr2026** | [GitHub](https://github.com/iterorganization/SOLPS-ITER/tree/master) | master | ✅ (2026-05-15) | Latest structured code (5-point stencil) |
| solps-iter_3.1.2_apr2026 | [GitHub](https://github.com/iterorganization/SOLPS-ITER/tree/master) | release/3.1.2 | ✅ (2026-05-15) | Latest structured code (9-point stencil) |
| solps-iter_wg_workflow_nov2025 | [GIT](https://git.iter.org/projects/BND/repos/solps-iter) | feature/wg_workflow | ✅ (2026-04-15) | Outdated but stable branch until it is superseded by the 3.2.1 release |
| **solps-iter_3.2.1_WG_apr2026** | [GitHub](https://github.com/iterorganization/SOLPS-ITER/tree/feature/wg-release) | feature/wg-release | ✅ (2026-05-17) | Latest Wide Grids code |

- The SOLPS-ITER code package is now distributed via [SOLPS-ITER GitHub](https://github.com/iterorganization/SOLPS-ITER), rather than the [SOLPS-ITER GIT](https://git.iter.org/projects/BND/repos/solps-iter) repository.
  - The new master version v. 3.0.10 (5-point stencil) and 3.1.2 (9-point stencil) are released with the first open-source distribution on [SOLPS-ITER GitHub](https://github.com/iterorganization/SOLPS-ITER) on April 3, 2026.
- Please note that only the AMNS-ADAS Git repository at ITER will provide data files that are not yet open-source, but available through IMAS Access Request.
- The ITER Organization does not provide support to open-source users, but they are welcome to report any issues they encounter and/or to start discussions about desired features at the respective locations on the [SOLPS-ITER GitHub](https://github.com/iterorganization/SOLPS-ITER) server.
- It is recommended to have installed v.1.2.5 of the MSCL library compiled with the same compiler as the SOLPS-ITER code components.
- Please refer to 1.6 Using a central installation in SOLPS-ITER User Manual for details.
- A large part of the changes in v.3.2.1 mirror similar ones done in the 3.0.10 structured code version
- All codes are installed at once, ~30 mins for the structured codes and ~1 hour for the Wide Grids code.

## How to use SOLPS-ITER v.3.0.10 on Omega
1. Load the public v.3.0.10 distribution on Omega
```tcsh
tcsh
cd /fusion/projects/codes/solps/SOLPS-ITER/public_code/solps-iter_3.0.10_apr2026
source setup.csh
```
This will:
- Unload all modules and load modules for SOLPS-ITER code
- Set and confirm DEVICE: `echo "Current DEVICE is: ${DEVICE}"`

## Getting a case restarted with v.3.0.10
Please refer to [SOLPS-ITER v. 3.0.10 Release Notes](https://confluence.iter.org/spaces/IMP/pages/904463613/SOLPS-ITER+v.+3.0.10+and+3.1.2+Release+Notes#)

## CSS installation: SOLPS-ITER v.3.0.8
Please note that Omega has the `solps_iter` module set up by the CSS team. 
```tcsh
# ${SOLPSTOP} will be /fusion/projects/codes/imas/c8/SOLPS-ITER/solps-iter_3.0.8_develop_test
tcsh
module purge
module load solps_iter
```

## How to use SOLPS-ITER v.3.2.1 Wide Grid on Omega
1. Load the public v.3.2.1 distribution on Omega
```tcsh
tcsh
cd /fusion/projects/codes/solps/SOLPS-ITER/public_code/solps-iter_3.2.1_WG_apr2026
source setup.csh
```





