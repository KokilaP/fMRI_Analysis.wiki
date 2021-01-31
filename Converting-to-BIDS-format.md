Purpose:
Re-organize subject and session data to follow the BIDS convention.

Software requirements:
dcm2niix ( [https://github.com/rordenlab/dcm2niix](https://github.com/rordenlab/dcm2niix) )
dcm2bids python package ( [https://pypi.org/project/dcm2bids/](https://pypi.org/project/dcm2bids/) )

Prepping for BIDS conversion:
1. Rename subject folders to a pattern like ```sub-01``` while session data for each subject can be ```ses-1```. For more information on BIDS specifications go here: [The Brain Imaging Data Structure](https://bids-specification.readthedocs.io/en/latest/index.html) 

2. Setup a Python environment on the cluster and install dcm2bids
   i. Create a Python environment
      ```
      virtualenv <environment name> --python=3.6
      ```
   ii. Activate the new environment
      ```
      source <environment name>/bin/activate
      ```
   iii. Install dcm2bids
      ```
      pip install dcm2bids
      ```
3. Setup dcm2niix by following install instructions here: [rordenlab / dcm2niix](https://github.com/rordenlab/dcm2niix)

4. Add file paths to your profile by editing _.bash_profile_ (Note)
   ```
   vi .bash_profile
   ```
   With the editor open, hit ```i``` to type in the line below:
   ```
   export DCM2NIIX="$PATH:$HOME/dcm2niix/build/bin"
   ```
   Leave edit mode with ```Esc```. Then save and exit with ```:wq```