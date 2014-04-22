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
