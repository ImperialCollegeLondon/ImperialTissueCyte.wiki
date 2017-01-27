# Details of TissueCyte system

TissueCyte 1000 is a serial two-photon tomography system, which is capable of imaging across volumes of tissue in an automated process. This is accomplished through serial sectioning of the tissue followed by block-face imaging across a defined volume. The imaging platform is produced and distributed by [TissueVision](http://www.tissuevision.com) and comes packaged with software which is used to execute the scanning process.

Imaging of a whole mouse brain can be conducted over the course of 24 hours, or longer depending on the resolution and volume of the scan. This makes TissueCyte a very powerful system for imaging whole tissue sample at cellular resolution, and consequently generates a tremendous amount of data. A typical scan can produce a terabyte or more of raw image data. Depending on the intention of the scan, the raw data will require stitching and analysis algorithms.

## The TissueCyte system

The following is a walkthrough of the system layout. 

### laser beam path

Excitation is generated with a Coherent Chameleon Ultra II class-4 laser. The laser is housed outside the enclosure and covers a 400 nm wavelength tuning range from 680 nm to 1080 nm. The laser beam path is incident on a sequence of mirrors which takes the beam path towards the back of the table before entering a Thorlabs liquid crystal variable retarder (LCVR) which allows the power of the laser to be adjusted through a voltage control unit. The laser beam then passes behind the TissueCyte enclosure and is reflected up and through the back of the enclosure. Inside the enclosure another set of mirrors reflects the beam through a Semrock FF670-SDi01 excitation/emission dichroic and the laser is projected and focused through a Nikon 16X, 0.8NA, 3.0 mm working distance, height adjustable objective. Laser light is focused into a tissue sample.

Emission light from the tissue is projected back through the objective, passes through the excitation/emission dichroic and is incident on a Chroma T560LPXR dichroic which splits the beam at 560 nm. Wavelengths >560 nm are collected by a PMT for channel 1 imaging. Remaining wavelengths are reflected onto a Chroma 500DCXR dichroic which splits the beam at 500 nm. Wavelengths <500 nm are reflected into a PMT for channel 3 imaging, whilst all remaining wavelengths between 500-560 nm are collected across a third PMT for channel 2 imaging. The wavelength collection range is therefore as follows.
* Channel 1, >560 nm, Red
* Channel 2, 500-560 nm, Green
* Channel 3, <500 nm, Blue

No filters are installed on the front of the PMTs, except for IR filters which block out laser light.

![TCoptics](https://github.com/gm515/gm515.github.io/blob/master/Images/TCoptics.jpg)

## The imaging process

Serial two-photon imaging is controlled by _Orchestrator_, software written by TissueVision, and is controlled by two computers, a master and slave system.

* The sample which is embedded in agarose, cross-linked with sodium borohydride buffer and submerged under phosphate buffer, is placed under the objective.
* Two-photon laser light is focused into the sample and a galvanometer mirror scans across a tile section of the tissue with emission light detected across the three PMTs for three channel detection.
* After a single tile is imaged, the sample is automatically moved into a new position to image a new tile. This tiled imaging process is conduced across the whole imaging area. For each tile, the objective height and laser power may also be adjusted to image deeper into the tissue. 
* After the defined imaging area is completed, the sample is moved towards a microtome where an attached blade cuts a section of the tissue with a specified thickness. 
* When a layer of tissue has been sectioned, the sample is moved back under the objective where the tiled imaging process is repeated. 
* This procedure is repeated across the defined volume of tissue. All raw images are stored onto a data drive which can be accessed for stitching and analysis.

## The stitching process

All images are collected as individual tiles which require a stitching process in order to acquire a complete view of the tissue. Stitching can be conducted with files supplied by TissueVision. However, we have constructed our own stitching pipeline which is far more stable, flexible and faster. The end result from any stitching process is a complete stack of images showing the imaging area across the whole volume of tissue. This can be used for visualisation and for post-imaging analysis.