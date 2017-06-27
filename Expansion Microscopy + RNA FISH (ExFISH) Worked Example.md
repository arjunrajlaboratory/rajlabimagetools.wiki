# Introduction
Almost all of this page is adapted from the normal RNA FISH [worked example,](https://bitbucket.org/arjunrajlaboratory/rajlabimagetools/wiki/workedExample) but slightly adapted for processing data that comes from expanded RNA FISH, for which the resulting spots are often slightly dimmer and more spread out than for normal FISH. The workflow is almost exactly the same, but employs slightly different parameters for the filtering that occurs in the [automated image processing](https://bitbucket.org/arjunrajlaboratory/rajlabimagetools/wiki/workedExample#markdown-header-automated-image-processing) step. 

You can download a sample data set to play with here: [ExFISH example data](https://bitbucket.org/arjunrajlaboratory/exFISH_workedexample/downloads)

1) First, segment and threshold your images as usual. See [Worked Example.](https://bitbucket.org/arjunrajlaboratory/rajlabimagetools/wiki/workedExample)

Contents:

[TOC]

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
In this case the new files are data001.mat and data002.mat. Going back to Matlab, you can see a tree view of the data structure that you've created by running:
```
#!matlab

>> improc2.viewImageObjectDataGraph();
```

![baseImObj.png](https://bitbucket.org/repo/gRe7Bo/images/3398854253-baseImObj.png)

# Automated image processing

From Matlab, run:
```
#!matlab

>> improc2.processImageObjects();
```
The program will spew out a bunch of text onto your command window as it processes each region you segmented for each channel and stores the results to disk. View the updated data structure by running:
```
#!matlab

>> improc2.viewImageObjectDataGraph();
```
![processedImObj.png](https://bitbucket.org/repo/gRe7Bo/images/2806681091-processedImObj.png)

The black borders around the ":Spots" and "Proc" data nodes indicate that they are processed. The red borders around the ":threshQC" nodes implies that they need an update. These nodes contain data resulting from human inspection of thresholds, which is next.

# Manual review and adjustment of detection thresholds

Automated image processing is a useful first step, but we almost always manually review and adjust the thresholds used to differentiate single molecule RNA-FISH spots from background. Launch the threshold review GUI:

```
#!matlab

>> improc2.launchThresholdGUI;
```
Adjust the spot detection threshold by clicking on the graph. Switch between segmented regions using the Prev and Next buttons, and between RNA-FISH channels using the popup menu. Left, right, double clicking or drag in  the image to zoom in, out, all the way out, or to rectangle, respectively.

Every time you try to switch between fields (Files), the reviewed thresholds are saved to disk. That means that when you reach the last segmented region and are satisfied, click "Next" even though there is no next file, just to ensure that your changes are saved. If you are unsure, look at the output in the command window as you work. It should look something like this once you've navigated to the end and clicked 'Next'
```
#!matlab

>> improc2.launchThresholdGUI;
	Reading data file: /Users/gauthamnair/rajlabExample/data001.mat
	Saving data file: /Users/gauthamnair/rajlabExample/data001.mat
	Reading data file: /Users/gauthamnair/rajlabExample/data002.mat
	Saving data file: /Users/gauthamnair/rajlabExample/data002.mat
```

Quit the threshold review GUI by closing all its open windows.
If you view the data graph now, you should see that the threshQC nodes are black, indicating that you've reviewed those thresholds:
```
#!matlab

>> improc2.viewImageObjectDataGraph();
```
![reviewedImObj.png](https://bitbucket.org/repo/gRe7Bo/images/4211055843-reviewedImObj.png)


# Extracting summarized data to a text file

Usually we want to figure out the distribution of RNA counts of our segmented regions or ask if there is some kind of correlation between the RNA counts of one gene and that of another. To do this, we usually export summarized data to a text file and open that in a program that is good for analyzing tabular data ([R](http://www.r-project.org) is an excellent choice).

Launch the data extractor:
```
#!matlab
>> dataExtractor = improc2.launchDataExtractor;
```

Specify that the number of RNA spots in channels cy, alexa, tmr should be extracted and put into columns
named cy.RNACounts, alexa.RNACounts, tmr.RNACounts respectively:
```
#!matlab
>> dataExtractor.extractFromProcessorData('cy.RNACounts', @getNumSpots, 'cy')
>> dataExtractor.extractFromProcessorData('alexa.RNACounts', @getNumSpots, 'alexa')
>> dataExtractor.extractFromProcessorData('tmr.RNACounts', @getNumSpots, 'tmr')
```

Extract the data to a comma separted file "example.csv" in your working directory:
```
#!matlab
>> dataExtractor.extractAllToCSVFile('example.csv')
```

You can then examine the file you just created. Here we're examining it in a terminal window:
```
$ cat ~/rajlabExample/example.csv
objArrayNum,objNum,isGood,cy.RNACounts,alexa.RNACounts,tmr.RNACounts
1,1,true,132,274,254
1,2,true,170,123,227
1,3,true,92,168,125
2,1,true,68,174,119
2,2,true,99,216,162
```

# Visualizing the spot calls and locations in individual planes

In order to visualize the spots you called on a plane by plane basis, you can use the spotInspector on a particular object and channel:

```
#!matlab
>> tools = improc2.launchImageObjectTools;
>> tools.navigator.tryToGoToArray(1);
>> tools.navigator.tryToGoToObj(1)
>> objectHandle = tools.objectHandle;
>> spotInspector(objectHandle,'alexa');
```
![spotInspector.png](https://bitbucket.org/repo/gRe7Bo/images/1650524954-spotInspector.png)

This concludes this worked example.