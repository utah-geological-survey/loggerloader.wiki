# Bulk Well Process
## 1. Input well info file
* This is the file that contains information about the wells that the transducers were in.  
* It must contain locationid (as an integer only), elevation (feet), stickup (feet), the barometer locationid that pairs with that well, and well name
* The default link provided is a direct download from the UGS water level database
## 2. Pick Sampling Network
* Each network, including the Snake Valley Wells, Snake Valley Wetlands, and the WRI project have different naming conventions for the transducer files. 
* Using this combo box will help the script automatically align the well file to the location id of the well that the transducer was in.
## 3. Pick directory with well files
* The application is designed to analyze all of the files in a single folder.
* Put all of the transducer files you want to analyze in a single folder and select this folder for this step.
* Including files in the directory that you DO NOT want to analyze will cause an error. This includes the well info file.
* Double-click the box to choose a folder
* barometer files must also be in this folder
* every barometer file listed for the corresponding wells in the well info table.
## 4. Match files in directory to well id
* use the combo boxes to match each well name to a file name
* some files may already have well names assigned; these should be double checked
* all well names and numbers come from the well info file loaded in step one
* each file in the folder should have a row in the well info file
## 5. Compute file info table
* Once the well names are matched to each file, the application will read through each file in the folder and create a table with information about that file
* it will gather header information and measurement interval information and output it into a file info table
## 6. Align well and barometer data
* this aligns each well to the corresponding barometer file and removes barometric pressure if the transducer is nonvented
## 7. Import manual data
* use the dialog to import manual readings
* this allows for multiple manual readings for each well
* manual readings do not have to be in order
## 8. Fix drift
* finally, transducer drift is removed.