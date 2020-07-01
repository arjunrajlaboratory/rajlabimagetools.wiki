Hello!

This is a worked example for the blob analysis module within rajlabimagetools. It was designed for the analysis of [nuclear speckles](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC3039535/pdf/cshperspect-NUC-a000646.pdf), but can also work for any sort of imaging blob. blobAnalyzer is situated within [rajlabimagetools](https://github.com/arjunrajlaboratory/rajlabimagetools/wiki) to enable associations with expression or transcription site data from immunoRNA- and DNA-FISH experiments. Distances between transcription sites and the nearest blob can be extracted, as can the features of the nearest blob (size, shape, intensity). 
  
blobAnalyzer was developed by [Allison Cote](allisoncote.com) and Kate Alexander. This wiki was created by Kate, Ally, and Nicolas Biddle, and last updated July 2020 by Kate Alexander.
  
Software Requirements: 
Software was developed in MATLAB 2018b
Requires two MATLAB addons: Computer vision and image processing toolbox 
Requires the most recent installation of [rajlabimage tools](https://github.com/arjunrajlaboratory/rajlabimagetools/wiki/Installation). 

### Setting Up Your Image Data
The initial data setup for blobAnalyzer is the same as for RNA-FISH and DNA-FISH: the images must be segmented, processed, and thresholded. The blob channel(s) must also be fitted before any data about the blobs/speckles can be extracted. If you have RNA-FISH or DNA-FISH data for your experiment, you should first run through the [worked example](https://github.com/arjunrajlaboratory/rajlabimagetools/wiki/workedExample) for spot calling and [transcription site GUI](https://github.com/arjunrajlaboratory/rajlabimagetools/wiki/Transcription-Site-Analysis) for transcription site analysis. When going through the [worked example](https://github.com/arjunrajlaboratory/rajlabimagetools/wiki/workedExample), you should also threshold the blob channel (see below for how the Thresholding step affects blob calling). After analyzing RNA- or DNA-FISH, you can pick back up here with blobAnalyzer at the “fitting” step. If you just have blob data, full steam ahead! The process is straightforward but will take some time. Let’s begin!  
  

To begin, navigate to folder where the image files are stored in MATLAB (the .tif files)

#### Segmenting
Start segment cells by copying the following into the MATLAB command window:
```
improc2.segmentGUI.SegmentGUI 
```
  
To segment the cells, using your mouse, highlight the area around each individual cell (also see “Segmenting cells” in [worked example](https://github.com/arjunrajlaboratory/rajlabimagetools/wiki/workedExample)). Do not highlight those that are partially cut off by the edge of the image. Give a little bit of room when highlighting so as to not lose part of a cell/nucleus. 

#### Processing
After segmenting, the next step is to process your images. To do this, copy the following into the MATLAB command window:
  
```
improc2.processImageObjects();
```
Wait for everything to finish running in the command window. You don’t need to do anything more here. 

#### Viewing image object
Throughout all of these steps, you can view what nodes you have created by copying the following into the MATLAB command window:
```
 improc2.viewImageObjectDataGraph to view which nodes have been created 
```

#### Thresholding
After processing, you’ll need to threshold your data. This will determine how many blobs there are in a given cell. This step will take a while but it is very important in determining how many blobs you will have per cell. First, copy the following into the MATLAB command window:
  
```
improc2.launchThresholdGUI; 
```
  
It’ll launch the threshold gui in which you’ll have to shift the contrast for each individual cell. First, on the bottom underneath the image of the cell where it says - Thresh, Fixed, FitToMax - select thresh. Then on the right where there is a graph with a pull down list of your nodes (gfp, cy, tmr, etc.) set the value to the point where the slope of the graph is 0 (where the graph evens out).

[[images/blobAnalyzer_worked_example/Threshold0.png]]

This value is what you’ll usually set the thresholding too, however sometimes you’ll need to shift the value around to match the speckles you see and or if there is no clear part where the graph evens out. Below is a comparison of a thresholded cell that has too few, too many, and the right amount of speckles detected. It shows the thresholding on the left and the blob analyzer gui (which we’ll get to later). This should help you determine what is the right place to threshold as well as allow you to see how thresholding impacts the number of speckles the program will detect. It’s okay if your thresholding is not perfect. The program leaves room for error. 

[[images/blobAnalyzer_worked_example/AllInOne.PNG]]


Some cells will appear blurry when you threshold them. If this happens, underneath the graph, there is a checkbox that says Good Object. Uncheck this box. 

[[images/blobAnalyzer_worked_example/Thresholdbad.png]]

Repeat this process for each node you have and then click the “next” box. Repeat this process until every image has been thresholded. When this is done, copy the data files (.mat files) to a new folder labeled “ThreshData”

#### Fitting
Next, you’ll need to fit your data so the data from the speckles can be extracted. To do this, copy the following into the MATLAB command window. The names of the node channels highlighted in green (gfp and alexa) should be changed to correspond to the names of your channels. 

```
dataAdder = improc2.processing.DataAdder();
unprocessedFittedData = improc2.nodeProcs.TwoStageSpotFitProcessedData();
dataAdder.addDataToObject(unprocessedFittedData, 'gfp', 'gfp:Fitted')
dataAdder.addDataToObject(unprocessedFittedData, 'alexa', 'alexa:Fitted')
dataAdder.repeatForAllObjectsAndQuit();
improc2.processing.updateAll
```


### Identifying Blobs 

Now that your data has been thresholded and fitted, you need to run the following commands in order to gather and extract data from each speckle. First, to detect the speckles, copy the following into the MATLAB command window. Do not do it all at once! Do each command one at a time and only do the channels you have. Ex. if you only have two channels (gfp and tmr) only copy the commands with gfp and tmr in them into the MATLAB command window. 

```
improc2.blobAnalyzer.addBlobNode('channelsToProcess','gfp')
improc2.blobAnalyzer.addBlobNode('channelsToProcess','tmr')
improc2.blobAnalyzer.addBlobNode('channelsToProcess','cy')
improc2.blobAnalyzer.addBlobNode('channelsToProcess','alexa')
```

Next, to get the intensity of each speckle, copy the following into the MATLAB command window. This part might seem complicated at first. In these steps, you’ll have to run commands for each channel you have (tmr, gfp, etc.) defined by one particular channel. You’ll have to repeat this process for each defined channel. An example is shown below: 
These commands are for the gfp channel. Enter each command in one at a time. Notice how certain commands change per channel. Make sure to change those for each channel you have. Ex. if you have the channels tmr and gfp, you’ll only input the two commands with tmr and gfp in them, not the one with cy. 
```
improc2.blobAnalyzer.addBlobIntensityNode('channelsToProcess', 'tmr', 'blobNode', 'gfp:Blob', 'nodeLabel','tmr:IntensitiesFromGfpBlob')
improc2.blobAnalyzer.addBlobIntensityNode('channelsToProcess', 'gfp', 'blobNode', 'gfp:Blob', 'nodeLabel','gfp:IntensitiesFromGfpBlob')
improc2.blobAnalyzer.addBlobIntensityNode('channelsToProcess', 'cy', 'blobNode', 'gfp:Blob', 
```

After this is done, input the following command into the MATLAB command window:

```
improc2.blobAnalyzer.addAreBlobsGood_annotation()
```

Then launch this command to view the speckles. It will open up a GUI similar to the thresholding GUI. 

```
improc2.blobAnalyzer.launchBlobReviewGUI('nodeLabel', 'gfp:Blob', 'channel', 'gfp')
```

On the right side of the GUI, there will be a check box called good blobs. Uncheck this if the blobs look bad (example shown below). 
This is what a good blob annotation looks like: 

[[images/blobAnalyzer_worked_example/GoodBlob.png]]

This is what a bad blob annotation looks like:

[[images/blobAnalyzer_worked_example/BadBlob.png]]

Also, as a side note, what you see in the GUI comes from your thresholding. The amount of speckles/blobs that appear here are determined by the thresholding. 
Here is the thresholding of a particular cell:

[[images/blobAnalyzer_worked_example/GoodBlobThresh.PNG]]

And Here is the blob annotation GUI of that same thresholded cell:

[[images/blobAnalyzer_worked_example/GoodBlobBlob.PNG]]

This will hopefully help you visualize and understand how the thresholding impacts the rest of your data. 


# Data Extraction (Include table/header of the types of data that can be collected)

There are two parts
to this: one is for data about the cells themselves and the other is about each blob in the cell. For cell data, each line of the output will be a single cell. For blob data, each line of the output will be an individual blob. 

### Cell Data Extraction

Coming soon! 

### Blob Data Extraction

Coming soon! 
