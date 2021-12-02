## Purpose
Going through how to run FMRIPREP scripts on a singularity

## Setting up FREESURFER
fMRIPrep needs image registration templates available on the FREESURFER tool. 
1. Create a ```derivatives``` directory in ```$BIDS_DIR```. Freesurfer will be downloaded to this ```derivatives``` folder when the fMRIPrep script is run. 
2. Download the FREESURFER certificate to a directory on the cluster or sphere. Access the license here: [The FreeSurfer license](https://fmriprep.org/en/stable/usage.html?highlight=freesurfer%20certificate#the-freesurfer-license)

## Setting up scripts
1. Create a bash script to run FMRIPREP commands. Refer to the sample script ```fmriprepBatch``` and edit options as necessary with <a href="https://fmriprep.org/en/stable/usage.html#command-line-arguments"> fMRIPrep command line arguments </a>

2. Create a job submission script with all the necessary paths specified. See below for sample script to run fmriprep for 10 subjects.
Note: edit paths with <>.
```
#!/bin/bash

export BIDS_DIR=<path to BIDS directory>
export SCRIPT_DIR=<path to directory with fmriprepBatch.sh>
export FS_LICENSE_DIR=<path to directory with freesurfer license>
export FMRIPREPIMAGE="/sscf/ssrde-storage/images/fmriprep-20.1.1.simg"
export SNG_EXEC="$PATH:/sscf/ssrde-storage/apps/singularity/bin"
export MAIN_DIR=<path to home eg. /home/AD/username>
export TEMP_DIR=<path to directory for storing temporary files eg. $SCRIPT_DIR/temp/>
export RUNFSRECONALL=true
export USETEMPLATEFLOW=true

sbatch --array=1-10 $SCRIPT_DIR/fmriprepBatch.sh
```