aMAP is a pipeline registration tool developed by Troy Margrie which can be used for the segmentation of high resolution data sets into identified anatomical regions. This makes it perfect for image data acquired using the TissueCyte system.

# Installation on macOS

Installation was found to not be as easy as indicated by the aMAP manual and several steps are required to workaround some technical issues. The method below has been confirmed to work on our Mac workstations, but the standard installation instructions issued with aMAP may suffice on Linux operating systems without any workaround needed.
1. Download the aMAP files from the [GitHub](https://github.com/SainsburyWellcomeCentre/aMAP/wiki) page which will include binaries for the software, atlas datasets and test data, should you want to do a test run beforehand. 
2. Unpack the binary files into a directory of your choice.

At this stage you can double-click on the aMAP Java application to load up the software and try inputting the test data downloaded earlier to be registered. Click on the “Run” button to start the registration process. If everything works correctly, the software will return details about progress on the bottom of the window. 

However, as in our case, we were immediately hampered by an error message. aMAP generates log and error files in the output folder when executed. Locate the error file and you should find the error corresponds to a missing limping library file within the directory structure `/opt/local/lib`. Specifically the version it is after is 1.4.14 which is unfathomably difficult to acquire. No other version will be accepted other than the one specified. To solve this issue do the following.
1. Install MacPorts using the following [link](https://www.macports.org/). This will create the directory structure `/opt/local/lib`. You could also manually create this structure.
2. Download libpng-1.4.14.tar.gz from the [link](https://sourceforge.net/projects/libpng/files/libpng14/older-releases/1.4.14/), and unpack this into any folder.
3. Open up Terminal and navigate to the directory of the unpacked libpng archive using the `cd` command.
4. In Terminal type in `./configure [--prefix=/opt/local]`.
5. Next type in `make check` then followed by `sudo make install`. This will install the libpng library files into the prefixed directory in step 4, which is also the directory that aMAP look in for the library originally.
6. Open up the directory `/opt/local/lib` to check that the files have been generated.

You should now be able to run aMAP without any error with the missing library file.
