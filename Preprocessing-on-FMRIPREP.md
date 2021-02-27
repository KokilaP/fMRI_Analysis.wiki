## Purpose
Going through how to run FMRIPREP scripts on a singularity

## Setting up scripts
1. Create a bash script to run FMRIPREP commands. Refer to the sample script ```fmriprepBatch``` and edit options as necessary with <a href="https://fmriprep.org/en/stable/usage.html#command-line-arguments"> fMRIPrep command line arguments </a>

2. Create a job submission script with all the necessary paths specified. See below for sample script to run fmriprep for 10 subjects
```
#!/bin/bash

export BIDS_DIR=$BIDS_DIR
export FMRIPREPIMAGE="/sscf/ssrde-storage/images/fmriprep-20.1.1.simg"
export SNG_EXEC="$PATH:/sscf/ssrde-storage/apps/singularity/bin"
export MAIN_DIR="$PATH:$HOME"
export RUNFSRECONALL=true
export USETEMPLATEFLOW=true

sbatch --array=1-10 $SCRIPT_DIR/fmriprepBatch.sh
```