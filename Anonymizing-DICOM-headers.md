Purpose: 
Removing personal information from DICOM header files

Software requirements: 
* XNAT DicomEdit ( https://wiki.xnat.org/xnat-tools/dicomedit )
* DicomBrowser ( https://nrg.wustl.edu/software/dicom-browser/ )

Setting up software on the cluster:
1. Download dicom-edit6-1.0.8-SNAPSHOT-jar-with-dependencies (https://bitbucket.org/xnatdcm/dicom-edit6/downloads/) to a storage location that can be accessed on the cluster
2. View dicom files to identify which dicom tags to remove (can use online dicom viewer tools like this: https://www.dicomlibrary.com/ or download DicomBrowser here: https://nrg.wustl.edu/software/dicom-browser/)
3. Create a dicom edit script (with .das extension) to specify which dicom header information to edit/remove (eg. see batch_anon.das)
4. Create batch script to edit all dicom files in a directory with the command:
```
java \
-jar dicom-edit6-1.0.8-SNAPSHOT-jar-with-dependencies.jar \
-s DICOM_EDIT_SCRIPT_DIR/batch_anon.das \
-i DICOM_SOURCE_DIR 
-o DICOM_OUTPUT_DIR
```
5. Submit script as a job to the cluster
