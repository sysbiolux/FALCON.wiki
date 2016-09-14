If FALCON calls a function that is missing, an error message is returned. 
It is likely then that the FALCON scripts are not yet added to the Matlab Path. 
The easiest solution is to browse to the FALCON pipeline folder and type “FalconInstall” on the command window in order to add scripts and all folders including examples to the Path. 
Alternatively, the users can also manually right-click on the FALCON folder and choose Add to Path -> Selected Folders and Subfolders. 
Typically the users should not encounter this issue if the users run the driver script or use the GUI version. 
Nevertheless, one might still face this problem if one chooses to specifically call a single FALCON function from another script or the command window.