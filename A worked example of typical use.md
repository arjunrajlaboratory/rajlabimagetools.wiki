# Setup

First make a directory to store the images and results of the analysis. Here we are making a directory in the user's home directory called rajlabExample:
```
$ mkdir ~/rajlabExample
```
Copy the images included with the rajlabimagetools distribution into the directory. The precise location of those files will depend on where exactly you installed rajlabimagetools. If your installation ended up in ~/Documents/MATLAB/rajlabimagetools you would copy the images as follows:
```
$ cp  ~/Documents/MATLAB/rajlabimagetools/+improc2/+tests/+data/*.tiff   ~/rajlabExample/
```
You can verify that the copy worked:
```
$ ls ~/rajlabExample/
alexa001.tiff cy001.tiff    dapi001.tiff  tmr001.tiff   trans001.tiff
alexa002.tiff cy002.tiff    dapi002.tiff  tmr002.tiff   trans002.tiff
```
Notice the very particular naming convention for the files. 

Now open Matlab and set your working directory to where we've just pasted all the images to.
```
#!matlab

>> cd ~/rajlabExample
```
We're ready to get started.

# Segmenting cells

Launch the segmenter GUI:
```
#!matlab

>> improc2.segmentGUI.SegmentGUI
```
Click "Start Segment", draw a region that encompasses a cell, and repeat these two actions until you've segmented as many cells as you want in this field. Then click "Save & Next" to go to the next field. Make sure to hit "Save & Quit" once you are done with the last field.

Segmenting creates and stores on disk the data structures that will store results of downstream data analysis. Switching over to a terminal window or file navigator you will see that a few new files have been created:
```
$ ls ~/rajlabExample/
alexa001.tiff cy001.tiff    dapi001.tiff  data001.mat   tmr001.tiff   trans001.tiff
alexa002.tiff cy002.tiff    dapi002.tiff  data002.mat   tmr002.tiff   trans002.tiff
```
In this case the new files are data001.mat and data002.mat.

# Automated image processing

Switching back to your Matlab window, run:
```
#!matlab

>> improc2.processImageObjects
```

which will immediately prompt you as follows:
```
#!matlab

	Reading data file: /Users/gauthamnair/rajlabExample/data001.mat
* If run will create processed data as follows:
	Channel 	 Processor Data Class
	alexa:	 improc2.procs.aTrousRegionalMaxProcData
	cy:	 improc2.procs.aTrousRegionalMaxProcData
	dapi:	 improc2.procs.DapiProcData
	tmr:	 improc2.procs.aTrousRegionalMaxProcData
	trans:	 improc2.procs.TransProcData
*!* Run as described above? (y/n) 
```
Type y and press enter. The program will spew out a bunch of text onto your command window as it processes each region you segmented for each channel and stores the results to disk.

# Manual review and adjustment of detection thresholds

Automated image processing is a useful first step, but we almost always go back, review and adjust the thresholds used to differentiate single molecule RNA-FISH spots from background. Launch the threshold review GUI:

```
#!matlab

>> improc2.launchThresholdGUI;
```
Adjust the spot detection threshold by clicking on the graph. Switch between segmented regions using the Prev and Next buttons, and between RNA-FISH channels using the popup menu. Left, right, double clicking or draggin on the image to zoom in, out, all the way out, or to rectangle, respectively.

Every time you try to switch between fields (Files), the reviewed thresholds are saved to disk. That means that when you reach the last segmented region and are satisfied, click "Next" even though there is no next file, just to ensure that your changes are saved. If you are unsure, look at the output in the command window as you work. It should look something like this once you've navigated to the end and clicked 'Next'
```
#!matlab

>> improc2.launchThresholdGUI;
	Reading data file: /Users/gauthamnair/rajlabExample/data001.mat
	Saving data file: /Users/gauthamnair/rajlabExample/data001.mat
	Reading data file: /Users/gauthamnair/rajlabExample/data002.mat
	Saving data file: /Users/gauthamnair/rajlabExample/data002.mat
```
