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

[[images/txnSites3_worked_example/pregaussian.png]]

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

[[images/txnSites3_worked_example/postgaussian.png]]

Then, your data is ready to move on to the first step: 

### Adding the "ManuallyClickedSpots" Node

Once your data is gaussian fitted you can run the following code, replacing the channel names with whatever channels you would like this node to depend on, and replacing the node name with basically anything you want. Here, our node name is 'ManuallyClickedSpots' and our channels are {'cy', 'tmr', and 'alexa'}:

```
tools = improc2.launchImageObjectBrowsingTools; % launches the tools we use to access the object handle
channels = {'cy','tmr','alexa'}; % list of channels this manually clicked node will be based on, for completeness I usually choose all channels
nodeName = 'ManuallyClickedSpots'; % name of the node, this can be basically anything you want
improc2.txnSites3.addClickedSpotsData(tools.objectHandle, 'channels', channels, 'nodeName', nodeName) % the command that actually does the adding, NOTE: there are practical defaults for channels and nodeName
```

Then, when you run:

```
improc2.viewImageObjectDataGraph
```

it should look like this:

[[images/txnSites3_worked_example/afteradding.png]]

Then you have successfully added the "ManuallyClickedSpots" node, and you are ready for the next step:

### Launching the Manually Clicked Spots GUI

To launch the GUI, you use a version of the following command:

```
improc2.txnSites3.launchGUI('channels', {'cy','alexa','tmr'}, 'nodeName', 'ManuallyClickedSpots')
```

where you can replace {'cy', 'alexa', 'tmr'} with whatever channels you want the GUI to have available to display, and you replace 'ManuallyClickedSpots' with whatever the node name was that you chose in the previous step, "Adding the "ManuallyClickedSpots" Node".

Then, something like this should appear:

[[images/txnSites3_worked_example/basicGUI.png]]

And that is your new transcription site GUI! The first thing you can try is messing around with the display. The "Display:" pushbuttons will toggle the various channels on and off. The three number series to the right of the "Display:" column is the color that each channel will be displayed in. You can replace those three number with any combination of 3 numbers between 0 and 1, which can make most colors you can think of. See here for three number codes for a variety of colors. Then you can decide how many of the brightest spots in each channel you want to highlight by placing the number of spots you want highlighted under the "Circle top:" column next to the channel of interest. In the picture above, the brightest two spots in the 'cy' channel are highlighted by white circles. You can also change the intensity display scale by putting any number in the "Manual Scale:" column on a per channel basis.

When you are ready to add points, you can do so either by clicking the "add point" button on the GUI OR pressing the alt/option key (NOTE: you have to press this key every time you want to add a point). Once you add a point, it will look something like this:

[[images/txnSites3_worked_example/GUIwithspot.png]]

where the spot you clicked is highlighted in blue, and the nearest thresholded spots are highlighted in the color assigned to them on the display control side of the GUI.

NOTE: Like threshold GUI, your data only saves every time you switch to a new file, so be careful not to exit before you've saved!

### Accessing the Data

When you're done picking transcription sites, when you run:
```
improc2.viewImageObjectDataGraph
```

it should look like this:

[[images/txnSites3_worked_example/postGUI.png]]

To access the data, you can use syntax similar to how you might access any other type of data in the rajlabimagetools format. Here's an example set of code to get you going which, when run in the folder with your data***.mat files, should extract the location of your manually clicked spots, the locations of each closest called spot for that manual spot, and the gaussian-fitted background-corrected intensities of each of the called spots that is near a clicked spots.

```
tools = improc2.launchImageObjectTools;

X = [];
Y = [];
Z = [];
channel = [];
pointID = [];
ints = [];
clickedX = [];
clickedY = [];
clickedPointID = [];
x = [];

while tools.iterator.continueIteration
        if (~tools.annotations.getValue('isGood'))
            tools.iterator.goToNextObject;
            continue;
        end
    X = tools.objectHandle.getData('ManuallyClickedSpots').X;
    Y = tools.objectHandle.getData('ManuallyClickedSpots').Y;
    Z = tools.objectHandle.getData('ManuallyClickedSpots').Z;
    ints = tools.objectHandle.getData('ManuallyClickedSpots').Intensity;
    channel = tools.objectHandle.getData('ManuallyClickedSpots').parentNodeName;
    pointID = tools.objectHandle.getData('ManuallyClickedSpots').pointID;
    clickedX = tools.objectHandle.getData('ManuallyClickedSpots').ClickedXs;
    clickedY = tools.objectHandle.getData('ManuallyClickedSpots').ClickedYs;
    clickedPointID = tools.objectHandle.getData('ManuallyClickedSpots').clickedPointID;
    
    Xs = [X; clickedX];
    Ys = [Y; clickedY];
    Zs = [Z; repmat("NA", length(clickedX), 1)];
    channels = [channel; repmat("manual", length(clickedX), 1)];
    intss = [ints'; repmat("NA", length(clickedX), 1)];
    pointIDs = [pointID; clickedPointID];
    objectNumber = repmat(tools.navigator.currentObjNum(), [length(Xs) 1]);
    arrayNumber = repmat(tools.navigator.currentArrayNum(), [length(Xs) 1]);
    x = [x; table(objectNumber, arrayNumber, ...
        Xs, Ys, Zs, channels, intss, pointIDs)];
        
    tools.iterator.goToNextObject()
end
```

This will create a table "x" that you can write to a csv to get all of your extracted data out of MATLAB.