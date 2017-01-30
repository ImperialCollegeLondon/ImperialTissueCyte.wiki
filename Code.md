# Code

This wiki contains details about some of the code which has been written for TissueCyte operation, stitching, and analysis. You can find scripts and code under the main [_Code_](https://github.com/gm515/ImperialTissueCyte) page on this GitHub repository.

# TissueCyte Parameter Generation Program

Part of the TissueCyte operation protocol requires defining the dimensions of the imaging area and how this translates to the number of tiles Orchestrator requires to cover this area during the scan.

In the original protocol this required a laborious process of moving the sample underneath the laser to define the left, right, front and back edge positions. The left-right edge distance is calculated and divided by the FOV to determine the number of X tiles. The same is done for the front-back distance to determine the number of Y tiles. The `setup.exe` supplied above installs a basic program which automatically calcualtes these values including the distance required to move the sample to the microtome cutting position and how to easily reach the front-left corner position from reference.

## Installation

Simply download the `setup.exe` above and run the executable to install the program. 

## Using Program

The program is very basic, think a specialist calculator, and is pretty self-explanatory to use. Simply type in the positions defined by the POS value, only including the sign if the value is negative and formating the value so the last digit is the first decimal place.

Click on `Generate Parameters` to automatically calculate the sample dimensions, distance required to move the sample to the microtome and the movement required to reach the front-left corner of the sample from a newly referenced stage position.

When satisfied, click on `Save Parameters File` to open up a save dialogue to save the parameters to a text file.

# Imperial Stitching Pipeline

*Updated for asynchronous stitching process*

TissueVision provide a stitching pipeline to process the raw image data and stitch each tile together to form single image covering the complete FOV of the scan. The pipeline is however prone to errors, slow, requires user input on several stages, uses both MATLAB and ImageJ/Fiji with user interaction required to initiate each stage, and also uses a deprecated version of the stitching plugin within ImageJ/Fiji which is computationally demanding and slow.

It was therefore more efficient to create a new stitching pipeline which is not only faster, but more amenable to modifications to allow different image processing, correction or analysis requirements. The current form of the stitching pipeline is termed asynchronous stitching as it collects images as they are generated from TissueCyte. Each raw image is processed by cropping the tiles by %1.8 pixels from each image edge (to remove illumination artefacts on the borders), followed by a rotation of 90°. All tiles within a layer are averaged together to generate an average illumination tile which each tile is subsequently divided by to correct for uneven intensities across a tile. Each processed tile is saved with a file name denoting its coordinate position within the layer. ImageJ/Fiji is called within MATLAB to perform stitching of all images for a layer. If TissueCyte fails to generate an image for a particular tile, the script will generate a blank tile to ensure a complete image tile set per layer. 

## Installation

Download MATLAB and ImageJ/Fiji if you don't already have it, then download the _asyncstitchic.m_ in the code directory and place them into folder added to the MATLAB path.

## Fiji

In Fiji, check the "Grid/Collection stitching" exists under `Plugins > Grid/Collection stitching`. It should already be installed as default. To install the MIJ package, go to `Help > Update Fiji` which will open the "ImageJ Updater" window. Click on "Manage update sites" on the bottom left, find the package "ImageJ-MATLAB" and check the checkbox on the left of the name. Close "Manage update sites" window and you'll see the necessary packages to install are listed in the updater window. Go ahead and click "Apply changes" to install the package. Restart Fiji if required.

Next you want increase the RAM memory available to Fiji to avoid errors with memory shortage. More RAM also allows the stiching plugin to execute faster whilst being slightly memory inefficient. Go to `Edit > Options > Memory & Threads...`. In the window that opens, you will see a Maximum Memory value which will be set to MB value. Change this value to no more than three-quarters of your total system memory. For example, a system with 32GB of RAM, change the maximum memory value to 24000MB. Do not exceed the three-quarters rule as this can make your system unstable. Remember, that the more RAM allocated to Fiji, the less there is available for other system processes!

Fiji should now be correctly configured, so close it down. When executing stitching scripts, you won't actually need to open Fiji yourself.

## Setting up MATLAB to run Fiji

The Grid/Collection stitching plugin requires Java version 8, but by default MATLAB only uses Java version 7. First install [Java version 8](https://java.com/en/download/) if not already installed on your system. 

Next go to the following [link](http://uk.mathworks.com/matlabcentral/answers/103056-how-do-i-change-the-java-virtual-machine-jvm-that-matlab-is-using-for-mac-os) and download the file `createMATLABShortcut.m`. If you are on **Windows** you can also find the relevent solution for creating a Java version 8 MATLAB environment with one of the links on the page. Open MATLAB and run the `createMATLABShortcut.m` script which will generate a "MATLAB_JVM" shortcut on your desktop. Double-click the shortcut and MATLAB using Java 8 should open. Confirm this by typing in `version –java` into the command terminal, which should return the version as 1.8.

To allow MATLAB to access the MIJ plugin you downloaded in Fiji earlier, in the command terminal, type in
```matlab
addpath('/Applications/Fiji.app/scripts');
savepath;
```
where `'/Applications/Fiji.app/scripts'` is the path to the installed scripts within Fiji. The path will be correct if Fiji is installed in the default "Applications" directory. If not, change the path accordingly. Confirm MIJ is set up by typing
```matlab
Miji;
```
which should return dialogue confirming an ImageJ/Fiji instance has been successfully loaded. Close the instance down with
```matlab
MIJ.exit();
```

As Fiji is now being run inside MATLAB, memory allocation is dependant on the memory of MATLAB itself. Maximise the MATLAB memory through `MATLAB > Preferences` then selecting "General" and "Java Heap Memory". Move the memory slider all the way to the right, apply the change then close down MATLAB. The MATLAB environment is now correctly configured for the scripts, however one more change is required, as below.

To finish the MATLAB configuration, you need to increase the system memory allocated for the number of open files you can have open. Open "Terminal" and type
```unix
launchctl limit maxfiles
```
to check how much memory is allocated for open files. Change this by typing the following
```unix
sudo launchctl limit maxfiles unlimited unlimited
```
to set the number of allowed open files to their maximum. You can check the change is confirmed by typing in
```unix
launchctl limit maxfiles 
```
again and comparing the new values to the old. This open files limit change is only temporary for the time the computer system is on. If the system is turned off or restarted, then you will need to redo this process.

## Running stitching

Starting the stitching pipeline is as simple as running the asycnstitchic.m script in MATLAB and choosing the root folder for the scan (the one created as the save directory for TissueCyte where the section folders are created to contain the raw tile images). Follow this by inputting in the requested scan details and choosing the channel to stitch. 

The script will start collecting the raw images and processing them. The script is designed to wait if the raw images have yet to be created.