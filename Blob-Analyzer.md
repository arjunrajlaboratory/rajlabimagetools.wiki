Hello!

This is a worked example for the blob analysis module within rajlabimagetools. It was designed for the analysis of [nuclear speckles](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC3039535/pdf/cshperspect-NUC-a000646.pdf), but can also work for any sort of imaging blob. Blob Analyzer is situated within [rajlabimagetools](https://github.com/arjunrajlaboratory/rajlabimagetools/wiki) to enable associations with expression or transcription site data from immunoRNA- and DNA-FISH experiments. Distances between transcription sites and the nearest blob can be extracted, as can the features of the nearest blob (size, shape, intensity). 
  
blobAnalyzer was developed by [Allison Cote](allisoncote.com) and Kate Alexander. This wiki was created by Kate, Ally, and Nicholas Biddle, and last updated July 2020 by Kate Alexander.
  
Software Requirements: 
* Software was developed in MATLAB 2018b
* Requires two MATLAB addons: Computer vision and image processing toolbox 
* Requires the most recent installation of [rajlabimage tools](https://github.com/arjunrajlaboratory/rajlabimagetools/wiki/Installation). 

# Setting Up Your Image Data
The initial data setup for blobAnalyzer is the same as for RNA-FISH and DNA-FISH: the images must be segmented, processed, and thresholded. The blob channel(s) must also be fitted before any data about the blobs/speckles can be extracted. If you have RNA-FISH or DNA-FISH data for your experiment, you should first run through the [worked example](https://github.com/arjunrajlaboratory/rajlabimagetools/wiki/workedExample) for spot calling and [transcription site GUI](https://github.com/arjunrajlaboratory/rajlabimagetools/wiki/Transcription-Site-Analysis) for transcription site analysis. When going through the worked example, you should also threshold the blob channel (see below for how the Thresholding step affects blob calling). After analyzing RNA- or DNA-FISH, you can pick back up here with blobAnalyzer at the “fitting” step. If you just have blob data, full steam ahead! 

To begin, navigate to folder where the image files are stored in MATLAB (the .tif files)

#### Segmenting
Start segment cells by copying the following into the MATLAB command window:
```
improc2.segmentGUI.SegmentGUI 
```
  
To segment the cells, using your mouse, circle the area around each individual cell (also see “Segmenting cells” in [worked example](https://github.com/arjunrajlaboratory/rajlabimagetools/wiki/workedExample)). 

#### Processing
After segmenting, the next step is to process your images. To do this, copy the following into the MATLAB command window:
  
```
improc2.processImageObjects();
```
Wait for everything to finish running in the command window. You don’t need to do anything more here. 

#### Viewing image object
Throughout all of these steps, you can view what nodes you have created by copying the following into the MATLAB command window:
```
 improc2.viewImageObjectDataGraph
```

#### Thresholding
After processing, you’ll need to threshold your data. First, copy the following into the MATLAB command window:
  
```
improc2.launchThresholdGUI; 
```
  
It’ll launch the threshold GUI in which you’ll check and adjust the threshold for each individual cell. First, on the bottom underneath the image of the cell where it says - Thresh, Fixed, FitToMax - select thresh. Then on the right where there is a graph with a pull down list of your nodes (gfp, cy, tmr, etc.) set the value to the point where the slope of the graph is 0 (where the graph evens out).

[[images/blobAnalyzer_worked_example/Threshold0.png]]

The thresholding step will influence the number of blobs detected, but it is not proportional to the number of circles you see in the Thresholding GUI. Below is a comparison of a thresholded cell that has low, medium, and high thresholding. It shows the thresholding on the left and the blob analyzer GUI (which we’ll get to later) on the right. You can see that the majority of blobs are detected regardless of where you threshold, but there are a few blobs that are lost when the Thresholding is set too low (we circled them in blue below).

[[images/blobAnalyzer_worked_example/InkedAllInOneRefined_LI.jpg]]

Repeat this process for each cell and channel in which you have blob data. 

#### Fitting
Next, you’ll need to fit your data so the data from the blobs can be extracted. To do this, copy the following into the MATLAB command window. The names of the node channels (gfp and alexa) should be changed to correspond to the names of your channels. 

```
dataAdder = improc2.processing.DataAdder();
unprocessedFittedData = improc2.nodeProcs.TwoStageSpotFitProcessedData();
dataAdder.addDataToObject(unprocessedFittedData, 'gfp', 'gfp:Fitted')
dataAdder.addDataToObject(unprocessedFittedData, 'alexa', 'alexa:Fitted')
dataAdder.repeatForAllObjectsAndQuit();
improc2.processing.updateAll
```

# Blob Analyzer
### Identifying Blobs 

Now that your data has been thresholded and fitted, you need to run the following commands in order to gather and extract data from each speckle. To detect the speckles, copy the following into the MATLAB command window (use the one(s) that has your blob channel name(s)). 

```
improc2.blobAnalyzer.addBlobNode('channelsToProcess','gfp')
improc2.blobAnalyzer.addBlobNode('channelsToProcess','tmr')
improc2.blobAnalyzer.addBlobNode('channelsToProcess','cy')
improc2.blobAnalyzer.addBlobNode('channelsToProcess','alexa')
```
### Blob Intensity Calculations
  
You can next extract the channel intensities of the blobs. In this process, you can extract the intensity of any channel from blobs defined in any channel.
  
For example, to get Gfp channel intensities from speckles defined by Gfp, use:
```
improc2.blobAnalyzer.addBlobIntensityNode('channelsToProcess', 'gfp', 'blobNode', 'gfp:Blob', 'nodeLabel','gfp:IntensitiesFromGfpBlob')
```
To get the Tmr intensities from speckles defined by Gfp, use:
```
improc2.blobAnalyzer.addBlobIntensityNode('channelsToProcess', 'tmr', 'blobNode', 'gfp:Blob', 'nodeLabel','gfp:IntensitiesFromGfpBlob')
```
### Manual review 
First, run the following:
```
improc2.blobAnalyzer.addAreBlobsGood_annotation()
```

Then use this command to view the speckles. It will open up a GUI showing the blob outlines called by MATLAB
```
improc2.blobAnalyzer.launchBlobReviewGUI('nodeLabel', 'gfp:Blob', 'channel', 'gfp')
```

On the right side of the GUI, there will be a check box called good blobs. Uncheck this if the blobs look bad (example shown below). 
This is what a good blob annotation looks like: 

[[images/blobAnalyzer_worked_example/GoodBlob.png]]

This is what a bad blob annotation looks like:

[[images/blobAnalyzer_worked_example/BadBlob.png]]

# Linking blob data with transcription site data
If you have DNA-FISH or RNA-FISH data accompanying your blob data, you can calculate the distance from each transcription site to the nearest blob. Before you do this, be sure to run through the  [transcription site GUI](https://github.com/arjunrajlaboratory/rajlabimagetools/wiki/Transcription-Site-Analysis), which will define the locations of your transcription sites. 
  
Double check what the node labels are called for your transcription sites and blobs. The below example will calculate the distances to the blob for the transcription site node called “tmralexa:TxnSites” and blob node called “gfp:Blob”:
```
improc2.blobAnalyzer.addBlobConnectionNode('tmralexa:TxnSites', 'gfp:Blob', 'nodeLabel', 'gfp:blobConnections')
```


# Data Extraction (Include table/header of the types of data that can be collected)

There are two parts
to this: one is for data about the cells themselves and the other is about each blob in the cell. For cell data, each line of the output will be a single cell. For blob data, each line of the output will be an individual blob. 

### Cell Data Extraction

Coming soon! 

### Blob Data Extraction

Coming soon! 
