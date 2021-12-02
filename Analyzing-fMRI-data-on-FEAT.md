## Purpose
To run first or higher level analysis on fMRI data using FEAT. Refer to this tutorial for more information: [FMRI SHORT COURSE WITH FSL](https://andysbrainbook.readthedocs.io/en/latest/fMRI_Short_Course/fMRI_Intro.html) 

## Create non-task related confounds
1. If using the sample matlab script ```create_confounds.m```, download [jsonlab-2.0](https://github.com/fangq/jsonlab/tree/v2.0) to allow MATLAB to read json files.
2. Create an sbatch script, ```runmatlabjob ``` as shown below:
```
#!/bin/bash
echo Starting matlab using $1 as input
matlab < $1
exit 0
```
3. Edit paths in the ```SET PARAMETERS``` section of ```create_confounds.m``` and run it on the cluster with the command: ```sbatch $SCRIPT_DIR/runmatlabjob create_confounds.m```

## Setting up scripts for first level analysis
[Work in Progress...]
