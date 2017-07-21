I made a custom program to load in NIFTI files (file format for MRI images) and allows the user to trace different depots of fat in the MRI images. These tracings can be saved and analyzed later. The program is called Visceral Fat Validation, which despite it's name, allows tracing for more than just visceral adipose tissue.
 
Installing Visceral Fat Validation on Windows
Download VisceralFatValidation-v1.0.1.0-Debug.zip from the VisceralFatValidation-Releases folder. (I will be sharing this with you via OneDrive)
Extract the contents of the ZIP file somewhere. 
Next, run the vcredist_x64.exe file within the folder. This program will install the necessary Visual Studio binaries that the program depends on. Note: On Windows, you might want to right-click and select "Run as Administrator"
Finally, run VisceralFatValidation.exe and it should run. 
Note: If you receive any DLL errors, please report them to me. This is a very likely issue as it is difficult to tell what the application depends on.
Tips for Using Visceral Fat Validation
There are two views: high resolution and low resolution. I did this because the layout doesn't look good on both high resolution monitors and low resolution monitors. Use high resolution if you have a 1920x1080 monitor or similar. Otherwise use low resolution. The view can be changed by going to View in the menu bar and selecting the view you desire.
If you hover over items in the settings menu, a tool tip with more information will come up.
You select the top-level directory that the NIFTI images are in for opening the files. (e.g. Subject0001_Initial directory)
You also select the top-level directory if you want to import tracing files. (e.g. directory where EAT.txt, IMAT.txt,etc are stored)
The software will only work on 64-bit computers since this is what I compiled it and the external libraries on
I will be sharing another folder named SubjectData_DixonAbdomen_2016 from OneDrive that is where the MRI images are at. When the program starts, File->Open (or Ctrl+O) and select a top-level directory and it will open that file. (e.g. Subject0001_Initial directory).
 

Then you can play around with the controls and try tracing some stuff. If you want to save the traced items you have, you can do File->Save As and select a folder where it will save that data.

That should be enough to get you started. Let me know if you have any questions at all.

Thanks,
Addison