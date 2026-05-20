These wiki pages are intended to support SOLPS-ITER code users on the Omega cluster at General Atomics. 
If you would like to contribute to these wiki pages for everyone, please get in touch with kwonk@fusion.gat.com.

## Code list and status
SOLPS-ITER codes using a central installation in `/fusion/projects/codes/solps/SOLPS-ITER/public_code`:
| Code | Source | Branch | Status (Compiled date) | Remarks |
|-------|-------|-------|-------|-------|
| solps-iter_3.0.9_aug2025 | [GIT](https://git.iter.org/projects/BND/repos/solps-iter) | master | ✅ (2026-05-19) | The last 3.0.9 master version |
| **solps-iter_3.0.10_apr2026** | [GitHub](https://github.com/iterorganization/SOLPS-ITER/tree/master) | master | ✅ (2026-05-18) | Latest structured code (5-point stencil) - The reference code version |
| solps-iter_3.1.2_apr2026 | [GitHub](https://github.com/iterorganization/SOLPS-ITER/tree/master) | release/3.1.2 | ✅ (2026-05-19) | Latest structured code (9-point stencil) - Work-in-progress |
| solps-iter_wg_workflow_nov2025 | [GIT](https://git.iter.org/projects/BND/repos/solps-iter) | feature/wg_workflow | ✅ (2026-05-19) | Outdated but stable branch until it is superseded by the 3.2.1 release |
| **solps-iter_3.2.1_WG_apr2026** | [GitHub](https://github.com/iterorganization/SOLPS-ITER/tree/feature/wg-release) | feature/wg-release | ✅ (2026-05-17) | Latest Wide Grids code |

- The SOLPS-ITER code package is now distributed via [SOLPS-ITER GitHub](https://github.com/iterorganization/SOLPS-ITER), rather than the [SOLPS-ITER GIT](https://git.iter.org/projects/BND/repos/solps-iter) repository.
  - The new master version 3.0.10 and 3.1.2 are released with the first open-source distribution on [SOLPS-ITER GitHub](https://github.com/iterorganization/SOLPS-ITER) on April 3, 2026.
  - The new Wide Grids code version 3.2.1 is released with the first open-source distribution on [SOLPS-ITER GitHub](https://github.com/iterorganization/SOLPS-ITER) on April 27, 2026.
  - The new code versions contain lots of bug fixes, new documentation, updates to the SOLPS-ITER Manual and configuration files, code clean-up, and output clarification/prettifying improvements, as reported/requested since the last release of the 3.0.9e and 3.1.1e versions.
- Please note that only the AMNS-ADAS Git repository at ITER will provide data files that are not yet open-source, but available through IMAS Access Request.
- The ITER Organization does not provide support to open-source users, but they are welcome to report any issues they encounter and/or to start discussions about desired features at the respective locations on the [SOLPS-ITER GitHub](https://github.com/iterorganization/SOLPS-ITER) server.
- All codes are installed and compiled at once, took ~30 mins for the structured codes and ~1 hour for the Wide Grids code.
  - Codes are compiled using environments and libraries from the CSS installations, but GKS, GR, and MSCL, since MSCL is recommended to be installed as v.1.2.5 compiled with the same compiler as the SOLPS-ITER code components.
  - The listed codes do not have the SOLPS-ITER and Eirene manuals in the `$SOLPSTOP/doc` folder

# How to start
## Setup for central installation
Set your own SOLPS run folder `${SOLPS_USER_DIR}`, which will be your `${SOLPSWORK}`
```tcsh
setenv SOLPS_USER_DIR 
```


## SOLPS-ITER v.3.0.10 master
1. Load the public v.3.0.10 distribution on Omega
```tcsh
cd ${SOLPS_USER_DIR}
tcsh
source /fusion/projects/codes/solps/SOLPS-ITER/public_code/solps-iter_3.0.10_apr2026/setup.csh
```
This will:
- Unload all modules and load modules for SOLPS-ITER code
- Set and confirm DEVICE: `echo "Current DEVICE is: ${DEVICE}"`

### Getting a case restarted with v.3.0.10
Please refer to [SOLPS-ITER v. 3.0.10 Release Notes](https://confluence.iter.org/spaces/IMP/pages/904463613/SOLPS-ITER+v.+3.0.10+and+3.1.2+Release+Notes#)


## SOLPS-ITER v.3.2.1 Wide Grids
1. Load the public v.3.2.1 distribution on Omega
```tcsh
tcsh
cd /fusion/projects/codes/solps/SOLPS-ITER/public_code/solps-iter_3.2.1_WG_apr2026
source setup.csh
```

## CSS installation: SOLPS-ITER v.3.0.8
Please note that Omega has the `solps_iter` module set up by the CSS team. 
```tcsh
# ${SOLPSTOP} will be /fusion/projects/codes/imas/c8/SOLPS-ITER/solps-iter_3.0.8_develop_test
tcsh
module purge
module load solps_iter
```

# References and Useful links
- Repository: [SOLPS-ITER GitHub](https://github.com/iterorganization/SOLPS-ITER)




