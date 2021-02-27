## Purpose
To ensure quality of fMRI data through visual and quantitative checks. Refer to here for more details about the tool: [MRIQC: Advancing the automatic prediction of image quality in MRI from unseen sites](https://doi.org/10.1371/journal.pone.0184661)

## Preparing scripts
1. Create a bash script to run FMRIPREP commands. Refer to the sample script ```mriqcBatch``` and edit options as necessary with [MRIQC command line arguments](https://mriqc.readthedocs.io/en/stable/running.html#command-line-interface)
2. Create a job submission script with all the necessary paths specified. See below for sample script to run mriqc for 10 subjects
```
#!/bin/bash

export BIDS_DIR=$BIDS_DIR
export MRIQCIMAGE="/sscf/ssrde-storage/images/mriqc-0.15.1.simg"
export SNG_EXEC="$PATH:/sscf/ssrde-storage/apps/singularity/bin"
export MAIN_DIR="$PATH:$HOME"

#sbatch --array=1-10 $SCRIPT_DIR/mriqcBatch.sh
```