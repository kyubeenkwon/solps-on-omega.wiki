# SOLPS-ITER on Omega
This wiki is intended to provide guidance on the central SOLPS-ITER installations on the Omega cluster at General Atomics.  
Please get in touch with kwonk@fusion.gat.com if you have any comments to improve this wiki for everyone or need help.

# User guideline
Please note that the `solps_iter` module on Omega is set up by the CSS team. The instructions below are for using the new master version v.3.0.10 released on April 3, 2026. Most of the libraries used to compile v.3.0.10, except GKS and MSCL, are from the CSS installation.
- The SOLPS-ITER code package is now distributed via [SOLPS-ITER GitHub](https://github.com/iterorganization/SOLPS-ITER), rather than the [IO GIT](http://git.iter.org/) repository anymore.
- Please note that only the AMNS-ADAS Git repository at ITER will provide data files that are not yet open-source, but available through IMAS Access Request.
- The ITER Organization does not provide support to open-source users, but they are welcome to report any issues they encounter and/or to start discussions about desired features at the respective locations on the [SOLPS-ITER GitHub](https://github.com/iterorganization/SOLPS-ITER) server.

## Central installation
- Please refer to 1.6 Using a central installation in SOLPS-ITER User Manual for details.
- 

## Codes using a central installation
List of SOLPS-ITER codes using a central installation in `/fusion/projects/codes/solps/SOLPS-ITER/public_code`.
| Code version | Source | Branch name | Status | Remarks |
|-------|-------|-------|-------|-------|
| solps-iter_3.0.9_aug2025 |  |  |  |  |
| **solps-iter_3.0.10_apr2026** | [GitHub](https://github.com/iterorganization/SOLPS-ITER/tree/master) | master |  |  |
| solps-iter_3.1.2_apr2026 |  |  |  |  |
| solps-iter_wg_workflow_nov2025 |  |  |  |  |
| **solps-iter_wg-release_apr2026** | [GitHub](https://github.com/iterorganization/SOLPS-ITER/tree/feature/wg-release) | feature/wg-release |  |  |

## How to use SOLPS-ITER v.3.0.10 on Omega
1. Load the public v.3.0.10 distribution on Omega
```tcsh
tcsh
cd /fusion/projects/codes/solps/SOLPS-ITER/public_code/solps-iter_3.0.10_apr2026
source setup.csh
```
This will:

- Unload all modules: `module purge`
- Set and confirm DEVICE: `echo "Current DEVICE is: ${DEVICE}"`

2. Confirm 
```tcsh
echo $DEVICE
```
3. Central installation

## Getting a case restarted with v.3.0.10
Please refer to [SOLPS-ITER v. 3.0.10 Release Notes](https://confluence.iter.org/spaces/IMP/pages/904463613/SOLPS-ITER+v.+3.0.10+and+3.1.2+Release+Notes#)

## CSS installation: SOLPS-ITER v.3.0.8
```tcsh
# ${SOLPSTOP} will be /fusion/projects/codes/imas/c8/SOLPS-ITER/solps-iter_3.0.8_develop_test
tcsh
module purge
module load solps_iter
```
Differences:

- 

## How to use SOLPS-ITER v.3.2.1 Wide Grid on Omega
1. Load the public v.3.2.1 distribution on Omega
```tcsh
tcsh
cd /fusion/projects/codes/solps/SOLPS-ITER/public_code/solps-iter_wg-release_apr2026
source setup.csh
```

You can use the `wg_workflow` branch, which is several months old, but it will remain stable with no development until the 3.2.1 release supersedes it. - Now 3.2.1. has been released
```
tcsh
cd /fusion/projects/codes/solps/SOLPS-ITER/public_code/solps-iter_wg_workflow_nov2025
source setup.csh
```

# Installing SOLPS-ITER
SOLPS-ITER code users on Omega generally do not need a local copy. The instructions below have been established to facilitate collaboration with the GA CSS team and to guide Omega users who intend to develop a local code version.
- The new master version v. 3.0.10 (5-point stencil) and 3.1.2 (9-point stencil) are released with the first open-source distribution on [SOLPS-ITER GitHub](https://github.com/iterorganization/SOLPS-ITER) on April 3, 2026.
- SSH method is recommended for GitHub clones, because HTTPS method only allows for read-only clones.
- Ensure that ssh configuration file does not include ‘PreferredAuthentications’ setting, as it can conflict with the IO GIT repository access protocol.
- For the users planning to do code development, the `develop` branch, which can be updated by `solps_iter_update_develop`, should be the start point.
## SOLPS-ITER v.3.0.10
Clone a copy of SOLPS-ITER from the [SOLPS-ITER GitHub](https://github.com/iterorganization/SOLPS-ITER) repository (open access):
```tcsh
# Clone and update the repo
cd /fusion/projects/codes/solps/SOLPS-ITER/public_code/${USER_NAME}
git clone git@github.com:iterorganization/SOLPS-ITER.git
git submodule init
git submodule update

# Position on the *master* branches in each of the submodules.
git checkout master
cd modules/B2.5
git checkout master
cd ../Eirene
git checkout SOLPS_master
cd ../DivGeo
git checkout master
cd ../Carre
git checkout master
cd ../adas
git checkout master
```

Clone the established configuration files for the SOLPS-ITER session environment on Omega
```tcsh
cp /fusion/projects/codes/solps/SOLPS-ITER/kwonk/share/SETUP/setup.csh.GA.ifort64 SETUP/.
cp /fusion/projects/codes/solps/SOLPS-ITER/kwonk/share/SETUP/config.GA.ifort64 SETUP/.
```

Source the SOLPS-ITER session environment and compile the code
```tcsh
source setup.csh
# Create the various configuration files for each of the SOLPS-ITER submodules if this is the first installation in your file space
first_setup
# `gmake depend` is necessary if you have not used one of the `solps-iter_update`scripts previously
gmake depend
gmake
```

