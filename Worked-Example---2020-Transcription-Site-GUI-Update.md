# Worked Example for 2020 Transcription Site GUI/Manual Spot Picking GUI Update

Hello!

This is a worked example for the Manual Spot Finding GUI (aka Transcription Site GUI) updated ~ June 2020 by [Allison Cote](allisoncote.com). 

### Setting Up Your Image Data

First, you must start with image data that has been segmented, processed, thresholded, and re-gaussian fitted by the rajlabimagetools suite. To learn how to do segmenting, processing, and thresholding, please see our [worked example](https://github.com/arjunrajlaboratory/rajlabimagetools/wiki/workedExample). 

After segmenting, processing, and thresholding, if you run the following command:
```
improc2.viewImageObjectDataGraph
```
it should look like this:


To re-gaussian fit the data, you can make the location of your data***.mat files the working directory in MATLAB, run the following code (commenting out whichever lines don't apply to your data based on what colors you've imaged in, this example is based on the data available with this copy of rajlabimagetools in +improc2/+tests/+data/):
```
dataAdder = improc2.processing.DataAdder();
unprocessedFittedData = improc2.nodeProcs.TwoStageSpotFitProcessedData();
dataAdder.addDataToObject(unprocessedFittedData, 'alexa', 'alexa:Fitted')
dataAdder.addDataToObject(unprocessedFittedData, 'cy', 'cy:Fitted')
% dataAdder.addDataToObject(unprocessedFittedData, 'nir', 'nir:Fitted')
% dataAdder.addDataToObject(unprocessedFittedData, 'gfp', 'gfp:Fitted')
dataAdder.addDataToObject(unprocessedFittedData, 'tmr', 'tmr:Fitted')

dataAdder.repeatForAllObjectsAndQuit();
improc2.processing.updateAll
```
After that, when you run the command
```
improc2.viewImageObjectDataGraph
```
it should look like this:


Then, your data is ready to move on to the first step: 

### Adding the "ManuallyClickedSpots" Node

Once your data is gaussian fitted 
