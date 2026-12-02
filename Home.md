These wiki pages are intended to support SOLPS-ITER code users using a central installation on the Omega cluster at General Atomics. 
If you would like to contribute to these wiki pages for everyone, please get in touch with KyuBeen (kwonk@fusion.gat.com).

# SOLPS-ITER codes on Omega
Please take care not to manually compile or update any code listed below to ensure others can continue working with the same version. The codes in bold are the latest standard versions.
SOLPS-ITER codes using a central installation in `/fusion/projects/codes/solps/SOLPS-ITER/public_code`:
| Code | Source | Branch | Status (Compiled date) | Notes |
|-------|-------|-------|-------|-------|
| solps-iter_3.0.9_aug2025 | [GIT](https://git.iter.org/projects/BND/repos/solps-iter) | master | ✅ (2026-05-19) | The last 3.0.9 master version |
| solps-iter_3.0.10_apr2026 | [GitHub](https://github.com/iterorganization/SOLPS-ITER/tree/master) | master | ✅ (2026-06-26) | The original 3.0.10 release of the structured code (5-point stencil, the reference code version) |
| **solps-iter_3.0.10_master** | [GitHub](https://github.com/iterorganization/SOLPS-ITER/tree/master) | master | ✅ (2026-12-02) | Latest structured code (5-point stencil) with `DEF_NYD=42`, `DEF_NADD=12` |
| solps-iter_3.1.2_apr2026 | [GitHub](https://github.com/iterorganization/SOLPS-ITER/tree/master) | release/3.1.2 | ✅ (2026-06-26) | Latest structured code (9-point stencil) - Work-in-progress |
| solps-iter_wg_workflow_nov2025 | [GIT](https://git.iter.org/projects/BND/repos/solps-iter) | feature/wg_workflow | ✅ (2026-05-19) | Outdated but stable branch until it is superseded by the 3.2.1 release |
| solps-iter_3.2.1_WG_release | [GitHub](https://github.com/iterorganization/SOLPS-ITER/tree/feature/wg-release) | feature/wg-release | ✅ (2026-07-16) | The original 3.2.1 release of the Wide Grids code |
| **solps-iter_3.2.1a_WG_aug2026** | [GitHub](https://github.com/iterorganization/SOLPS-ITER/tree/feature/wg-release) | feature/wg-release | ✅ (2026-08-28) | Latest Wide Grids code |

- The SOLPS-ITER code package is now distributed via [SOLPS-ITER GitHub](https://github.com/iterorganization/SOLPS-ITER), rather than the [SOLPS-ITER GIT](https://git.iter.org/projects/BND/repos/solps-iter) repository.
  - The new 3.0.10 master and 3.1.2 versions were released with the first open-source distribution on April 3, 2026.
  - The new 3.2.1 Wide Grids code version was released with the first open-source distribution on April 27, 2026.
    - The [GOAT](https://github.com/TME-TFE/goat) (Grid Optimization and Adaptation Toolbox) program v.1.0.0-beta, which can be used to build meshes for the Wide Grids code version, was released with the first open-source distribution on June 15th, 2026.
  - The new code versions contain lots of bug fixes, new documentation, updates to the SOLPS-ITER Manual and configuration files, code clean-up, and output clarification/prettifying improvements, as reported/requested since the last release of the 3.0.9e and 3.1.1e versions.
- The listed codes are installed and compiled at once, took ~30 mins for both the structured and the unstructured (Wide Grids) codes.
  - Codes are compiled using environments and libraries from the CSS installations, but GKS, GR, and MSCL, since MSCL is recommended to be installed as v.1.2.5 compiled with the same compiler as the SOLPS-ITER code components.
  - SOLPS-ITER and Eirene manuals are not installed in the `$SOLPSTOP/doc` folder.
- Please note that only the AMNS-ADAS Git repository at ITER will provide data files that are not yet open-source, but available through IMAS Access Request.
- The ITER Organization does not provide support to open-source users, but they are welcome to report any issues they encounter and/or to start discussions about desired features at the respective locations on the [SOLPS-ITER GitHub](https://github.com/iterorganization/SOLPS-ITER) server.
- The minutes of the previous Forums are all archived ​on the [SOLPS-ITER MS Teams page](https://iterorganization.sharepoint.com/:f:/r/sites/SOLPS-ITER/Shared%20Documents/General/SOLPS-ITER/SOLPS-ITER%20User%20Forums?csf=1&web=1&e=NVSura)

## Why central installation?
Central installation enables users to create meshes, etc. under `${SOLPSTOP}/modules/.../${DEVICE}/${USER}` instead of `${SOLPSTOP}/modules/.../${DEVICE}` for the scripts such as `dg`, `carre`, `carre2`, and `triang`. 
The `solps-iter` Linux group on Omega is necessary to achieve the appropriate permissions for each `${DEVICE}` subdirectory.
SOLPS-ITER code provides the script `add_central_device` to avoid permission issues when the first user creates a `${DEVICE}` directory. You may ask KyuBeen (kwonk@fusion.gat.com) to create the appropriate `${DEVICE}` directory if needed.
Please refer to Section 1.6 "Using a central installation" in the SOLPS-ITER User Manual for details.

Loading SOLPS-ITER environment using a central installation will: 
- Specify a run directory `${SOLPSWORK}` for each user
  - `${SOLPSWORK}=/fusion/projects/solps-results/${USER}` by default
  - `${SOLPSWORK}=${SOLPS_USER_DIR}` if each user had set `${SOLPS_USER_DIR}`
- Create a file `SOLPSTOP` which contains the value for `${SOLPSTOP}`
- Source `${SOLPSWORK}/setup.csh.local` if it exists

# How to start
## Prerequistes
1. Request to be added to the `solps-iter` Linux group on Omega.
2. Create your own directory `/fusion/projects/solps-results/${USER}` if it doesn't exist
```tcsh
mkdir /fusion/projects/solps-results/${USER}
```
3. (Optional) If you set `${SOLPS_USER_DIR}`, your run directory `${SOLPSWORK}` will be `${SOLPS_USER_DIR}` instead of `/fusion/projects/solps-results/${USER}`.
```tcsh
vim ~/.tcshrc
setenv SOLPS_USER_DIR ${ANYWHERE_YOU_WANT_TO_RUN_SOLPS}
```

## Load SOLPS-ITER environment
Load the public SOLPS-ITER v.3.0.10 environment from your desired directory for `${SOLPSWORK}`
```tcsh
tcsh
cd /fusion/projects/solps-results/${USER}  # Or, cd ${SOLPS_USER_DIR} if it exists.
# SOLPS-ITER v.3.0.10 master
source /fusion/projects/codes/solps/SOLPS-ITER/public_code/solps-iter_3.0.10_apr2026/setup.csh
# SOLPS-ITER v.3.2.1 Wide Grids
source /fusion/projects/codes/solps/SOLPS-ITER/public_code/solps-iter_3.2.1_WG_apr2026/setup.csh
```
This will:
- `module purge` and load modules for SOLPS-ITER code
- Set the environment variable ${DEVICE} and print it out: `echo "Current DEVICE is: ${DEVICE}"`


### Getting a case restarted with v.3.0.10
Because of the various code changes and bug fixes implemented in this new version, users should expect some slight changes to their solutions.
Of course, to facilitate converting older cases or building new cases from scratch, the Uinp, b2yt, and b2sxdr programs have been modified to produce input files already compatible with version 3.0.10, which should not preclude a visual inspection of all relevant input files, as is best practice.
Please refer to [SOLPS-ITER v. 3.0.10 Release Notes](https://confluence.iter.org/spaces/IMP/pages/904463613/SOLPS-ITER+v.+3.0.10+and+3.1.2+Release+Notes#) for the details.
- If running an existing 3.0.9 case, continuation of this case with the 3.0.10 version should be possible without any special additional preparations (except checking the ENEPAR setting for BCs with BCENE=15), although it is recommended to correct the input files following the information given above or run a b2yt conversion step to apply all automated corrections
- If you are restarting a case from input files created using code from before November 2019, you should delete the existing fort.1[0-5] files as there was an internal change in Eirene that has modified the content of these files.
- If you were previously using NetCDF3, you may not be able to append to your older *.nc files and would then need to delete/rename them.
- To take advantage of the new NetCDF quantities that can now be saved in b2time.nc and associated files, the older files should not be carried over (otherwise only the previously defined quantities will be saved), or the time history should be reset by giving the b2mndr_stim switch in b2mn.dat a positive or zero value.

### Getting a case restarted with v.3.2.1 Wide Grids
It has been reported that continuing an existing SOLPS-ITER 3.0.x run with the Wide Grids code, if still using the same grid, is often unsuccessful.


## CSS installation: SOLPS-ITER v.3.0.8
Please note that Omega has the `solps_iter` module set up by the CSS team. 
```tcsh
# ${SOLPSTOP} will be /fusion/projects/codes/imas/c8/SOLPS-ITER/solps-iter_3.0.8_develop_test
tcsh
module purge
module load solps_iter
```

## GOAT
We should not expect that everything will fully work out of the box since the current GOAT is still a beta version, but it already seems well advanced.


# References and Useful links
- [SOLPS-ITER GitHub](https://github.com/iterorganization/SOLPS-ITER)
- [SOLPS-ITER Confluence](https://confluence.iter.org/spaces/IMP/pages/178135134/SOLPS-ITER)
