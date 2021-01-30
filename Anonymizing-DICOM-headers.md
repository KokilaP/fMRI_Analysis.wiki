Purpose: 
Removing personal identifiable information from DICOM header files

Software requirements: 
* XNAT DicomEdit ( https://wiki.xnat.org/xnat-tools/dicomedit )
* DicomBrowser ( https://nrg.wustl.edu/software/dicom-browser/ )

Setting up software on the cluster:
1. Download dicom-edit6-1.0.8-SNAPSHOT-jar-with-dependencies (https://bitbucket.org/xnatdcm/dicom-edit6/downloads/) to a storage location that can be accessed on the cluster
2. View dicom files to identify which dicom tags to remove (can use online dicom viewer tools like this: https://www.dicomlibrary.com/ or download DicomBrowser here: https://nrg.wustl.edu/software/dicom-browser/)
3. Create a dicom edit script (with .das extension) to specify which dicom header information to edit/remove.
   Example contents of _batch_anon.das_ script:
   ```
   version "6.1"

   - (0010,00XX)  // Deleting all patient info
   ```
4. Create a bash script to edit all DICOM files in the subject directory. Sample _edit_dicom_ contents:
   ```
   !#/bin/bash
   
   java \
   -jar dicom-edit6-1.0.8-SNAPSHOT-jar-with-dependencies.jar \
   -s $DICOM_EDIT_SCRIPT_DIR/batch_anon.das \
   -i $DICOM_SOURCE_DIR \
   -o $DICOM_OUTPUT_DIR
   ```
5. Create a job submission script, _submit_dicom_ to run on the cluster after setting needed path directories
   ```
   !#/bin/bash
   #SBATCH -J edit_dicom
   #SBATCH -o $HOME/log.out   

   export DICOM_EDIT_SCRIPT_DIR="" 
   export DICOM_SOURCE_DIR=""
   export DICOM_SOURCE_DIR=""
   export DICOM_OUTPUT_DIR=""

   echo Editing DICOM files with $1 as input

   exit 0
   ```
6. Submit job to the cluster with the command:
   ```
   sbatch $HOME/submit_dicom $HOME/edit_dicom
   ```
