# Introduction
gen.sh generates input files and scripts to run on QE.  

You can set the most altered parameters using the variables in the _INPUT SIDE_ and create your own if you like. You can go through the code to change less altered parameters. __DO NOT PUT SPACES IN THE NAMES OF FILES AND FOLDERS. IT WILL BREAK.__ You can you underscores. You get a folder after running the script and you have to put the folder in path you defined in `D_INN` variable (description ont this is provided below). Say, your have put as following
```
D_PREF=graphene
D_INN="/home/user/folder/$D_PREF"
```
Running `gen.sh` will give you a folder named `graphene` and you have to put this folder in `/home/user/folder`.

# Definition of the used variables
## `NPP` for setting MPI
* Put the number of cores (_physical_ cores, not _logical_) you want the simulation to run on to. (__Recommended__ for parallel version of QE)
* Use `-1` for not using MPIRUN for simulation. __You must use it if you are running serial version of QE or else mpirun will run copies of the same simulation instead of dividing the workload between the cores__

## Switches
* Use `1` for generating that file and `O` for not generating.

|Keyword|File type|
|-|-|
|`CRE_VC_RLX`| VC-Relax |
|`CRE_RLX`| Relax |
|`CRE_SCF`| SCF |
|`CRE_BAND_NSCF`| Band NSCF |
|`CRE_BAND`| Band (outputs plot-able files of band diagram) |
|`CRE_DOS_NSCF`| DOS NSCF |
|`CRE_DOS`| DOS (outputs plot-able files of DOS) |
|`CRE_PROJWFC`| PDOS |
|`CRE_PP_SCF`| SCF| for Charge density difference (CDD) or Space charge density distribution |
|`CRE_PP`| CDD (outputs plot-able files of CDD) |
|`CRE_VB_CB`| for Space charge density distribution of VB and CB (outputs plot-able files) |
|`CRE_PH`| Phonon dispersion |


## Name of the files and folder

|Keyword|Description|
|-|-|
|`PREFIX`|Name of the file|
|`D_PREF`|Name of the folder|

## Paths
All the output files will be saved in `/$D_INN/$D_PREF/OUT` folder

|Keyword|Description|
|-|-|
|`D_INN`|Path of the folder where the input files kept. __Must put $D_PREF at the end__. eg. /home/user/folder/$D_PREF |
|`D_PSEUDO`|Path of the folder where Pseudopotential files are kept|
|`D_QEE`|Path of the bin folder of QE|

## Parameter of the Structure
You can search the Equivalent syntax in the website of QE reference
|Keyword|Equivalent of|
|-|-|
|`A`|`a`|
|`C`|`c`|
|`NAT`|`nat`|
|`NTYP`|`ntyp`|
|`ECUTW`|`ecutwfc`|
|`ECUTRHO`|`ecutrho`|
|`ATOM_SPE`|`ATOMIC SPECIES`|
|`ATOM_POS`|`ATOMIC POSITIONS`|
|`COORDINATE_TYPE`|defines the coordinate type (only for relax calc)|

## K points

|Keyword|K_POINTS for|
|-|-|
|`K_SCF`|`.scf` file|
|`K_BANDS`|`.band_nscf` file|
|`K_DOS`|`.dos_nscf` file|
---
## FOR CHARGE DENSITY CALCULATIONS ONLY
### Heterostructure
These values are for the heterostructure only.

|Keyword|Equivalent of|
|-|-|
|`PP_A`|`a`|
|`NAT_h`|`nat`|
|`NTYP_h`|`ntyp`|
|`ATOM_SPE_heter`|`ATOMIC SPECIES`|
|`ATOM_POS_heter`|`ATOMIC POSITIONS`|

### Single layer 1
These values are for the 1st layer only.

|Keyword|Equivalent of|
|-|-|
|`PREFIX_1`|`a`|
|`NAT_1`|`nat`|
|`NTYP_1`|`ntyp`|
|`ATOM_SPE_1`|`ATOMIC SPECIES`|
|`ATOM_POS_1`|`ATOMIC POSITION`|

### Single layer 1
These values are for the 2nd layer only.

|Keyword|Equivalent of|
|-|-|
|`PREFIX_2`|`a`|
|`NAT_2`|`nat`|
|`NTYP_2`|`ntyp`|
|`ATOM_SPE_2`|`ATOMIC SPECIES`|
|`ATOM_POS_2`|`ATOMIC POSITION`|
### For space charge density distribution of VB and CB

|Keyword|Equivalent of|
|-|-|
|`KBAND_VB`|`kband` for VB|
|`KBAND_CB`|`kband` for CB|
|`KPOINT_VB`|`kpoint` for VB|
|`KPOINT_CB`|`kpoint` for CB|
---
## FOR PHONON DISPERSION ONLY
|Keyword|Equivalent of|
|-|-|
|`NQ1`|`nq1`|
|`NQ2`|`nq2`|
|`NQ3`|`nq3`|

- Put required Q points in `Q_POINTS` section in the same format as `K_BANDS`.

