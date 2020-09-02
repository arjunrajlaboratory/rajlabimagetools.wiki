Hello!

This is a worked example for the blob analysis module within rajlabimagetools. It was designed for the analysis of [nuclear speckles](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC3039535/pdf/cshperspect-NUC-a000646.pdf), but can also work for any sort of imaging blob. Blob Analyzer is situated within [rajlabimagetools](https://github.com/arjunrajlaboratory/rajlabimagetools/wiki) to enable associations with expression or transcription site data from immunoRNA- and DNA-FISH experiments. Distances between transcription sites and the nearest blob can be extracted, as can the features of the nearest blob (size, shape, intensity). 
  
blobAnalyzer was developed by [Allison Cote](allisoncote.com) and Kate Alexander. This wiki was created by Kate, Ally, and Nicholas Biddle, and last updated July 2020 by Kate Alexander.
  
Software Requirements: 
* Software was developed in MATLAB 2018b
* Requires MATLAB addons: Computer vision, image processing toolbox, antennae toolbox, Statistics and Machine Learning toolbox 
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


# Data Extraction

Now that you’re done, it’s time to extract all of your data. There are three levels of data extraction for blobs. 
Cell data
Blob data
Transcription site data

## Cell Data Extraction
Extracts data for each cell. 
#### Get data for just one blob channel (simplest)
You will need to edit the first few lines to reflect the directory path that contains your data ("extractionDir"), what you would like your file to be called ("eid"), a unique identifier for your experiment ("identifier"), and your node names ("blobNode1" and "intensity1fromBlob1"). In all of these cases, you should edit the text within the ' '.
```
%% extract data to
%% edit below to the directory that your data is in
extractionDir = '/Users/kaalexa/Desktop/p21cy5_HMGA1tmr/dmso';
 
% This is what the file will be called
eid = '/cellSpeckleData_dmso';
identifier = 'dmso';
    
%blob node names, edit accordingly
blobNode1 = {'gfp:Blob'};
intensity1fromBlob1 = {'gfp:IntensitiesFromGfpBlob'};
 
 
%pixel size
pixel = 0.13;
 
tools = improc2.launchImageObjectTools;
outName = strcat(strcat(extractionDir, char(eid)), '.txt');
fileID = fopen(outName,'w');
 
%this will be what your header columns are called
fprintf(fileID, 'arrayNumber\t');
fprintf(fileID, 'objectNumber\t');
fprintf(fileID, 'numBlobs1\t');
fprintf(fileID, 'areaBlob1\t');
fprintf(fileID, 'perimeterBlob1\t');
fprintf(fileID, 'medianIntensity1From1\t');
fprintf(fileID, 'normIntensity1From1\t');
fprintf(fileID, 'medianExtent1\t');
fprintf(fileID, 'medianEccentricity1\t');
fprintf(fileID, 'nuclearArea\t');
fprintf(fileID, 'identifier\t');
fprintf(fileID, '\n');
 
%this while loop goes through each cell one at a time
while tools.iterator.continueIteration
    % take only objects that have 'isGood' box checked
    if (~tools.annotations.getValue('isGood'))
        tools.iterator.goToNextObject;
        continue;
    end
    % take only objects that have 'areBlobsGood' box checked
    if (~tools.annotations.getValue('areBlobsGood'))
        tools.iterator.goToNextObject();
        continue;
    end
    
    % getting the data
    arrayNumber = tools.navigator.currentArrayNum();
    objectNumber = tools.navigator.currentObjNum();     
    numBlobs1 = tools.objectHandle.getData(blobNode1).numberOfBlobs;
    totalBlobArea1 = tools.objectHandle.getData(blobNode1).totalBlobArea.*pixel;
    totalBlobPerim1 = tools.objectHandle.getData(blobNode1).totalBlobPerimeter.*pixel;
    medianIntensity1fromBlob1 = tools.objectHandle.getData(intensity1fromBlob1).totalBlobMedianIntensity;
    medianIntensity1fromNotBlob1 = tools.objectHandle.getData(intensity1fromBlob1).nuclearNotBlobMedianIntensities;
    normIntensity1fromBlob1 = medianIntensity1fromBlob1/medianIntensity1fromNotBlob1;
    extents1 = tools.objectHandle.getData(blobNode1).blobExtents;
    medianExtents1 = median(extents1);
    eccentricities1 = tools.objectHandle.getData(blobNode1).blobEccentricities;
    medianEccentricities1 = median(eccentricities1);
    nucleusArea = tools.objectHandle.getData(blobNode1).nucleusArea.*pixel;
    
    % printing the data to the file
    fprintf(fileID, '%d\t', arrayNumber); 
    fprintf(fileID, '%d\t', objectNumber); 
    fprintf(fileID, '%d\t', numBlobs1); 
    fprintf(fileID, '%f\t', totalBlobArea1); 
    fprintf(fileID, '%f\t', totalBlobPerim1); 
    fprintf(fileID, '%f\t', medianIntensity1fromBlob1); 
    fprintf(fileID, '%f\t', normIntensity1fromBlob1); 
    fprintf(fileID, '%f\t', medianExtents1); 
    fprintf(fileID, '%f\t', medianEccentricities1); 
    fprintf(fileID, '%f\t', nucleusArea); 
    fprintf(fileID, '%s\t', identifier);
    fprintf(fileID, '\n');
    tools.iterator.goToNextObject()
end
fclose(fileID);

```
After making edits, copy paste the script into MATLAB and hit enter. The resulting tab-delimited text file will look like this, with a header row followed by data for one cell per line:
```
arrayNumber	objectNumber	numBlobs1	areaBlob1	perimeterBlob1	medianIntensity1From1	normIntensity1From1	medianExtent1	medianEccentricity1	nuclearArea	identifier	
1	1	19	55.120000	41.511711	1670.500000	1.347177	0.666667	0.814690	808.210000	dmso	
1	2	17	58.110000	38.664776	1544.500000	1.293551	0.716667	0.786866	1206.530000	dmso	
1	3	36	60.320000	45.855558	1658.750000	1.321713	0.822917	0.745356	1456.390000	dmso	
1	4	27	69.160000	49.120209	1759.000000	1.356207	0.666667	0.773769	1366.040000	dmso	
1	5	38	92.950000	66.734881	1816.500000	1.355597	0.690689	0.733703	1760.590000	dmso	
1	6	32	51.090000	40.610949	1704.500000	1.323370	0.711111	0.662444	1172.210000	dmso	
1	7	32	56.550000	46.698645	1613.250000	1.338797	0.700000	0.711126	1126.320000	dmso	
1	8	35	79.560000	59.360251	1679.500000	1.317255	0.750000	0.737802	1503.710000	dmso
```
Using the arrayNumber and objectNumber, you can go back to the blobReviewGUI, and check if the numbers seem reasonable. This can be especially useful if you detect outlier cells.


## Blob Data Extraction
Extracts data for each blob.

## Transcription Site Data Extraction
Extracts data for each transcription site. 
