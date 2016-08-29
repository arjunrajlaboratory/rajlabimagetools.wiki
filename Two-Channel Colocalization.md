[TOC]

# Introduction
Much of this page is adapted from the SNPFISH Colocalization Guide.

This guide will quickly detail the steps needed to perform two-channel colocalization, e.g., for odds-evens experiments or for colocalization of a single channel with spot-like autofluorescence. You can download a sample data set to play with here: [Two-Channel Example Data](https://bitbucket.org/arjunrajlaboratory/snpfish_worked_example/downloads) TO EDIT

1) First, segment and threshold your images as usual. See [Worked Example.](https://bitbucket.org/arjunrajlaboratory/rajlabimagetools/wiki/workedExample)

# YAML Files

You will need to make a YAML file with your experimental details and have this in your data directory. See the [YAML Guide](https://bitbucket.org/arjunrajlaboratory/rajlabimagetools/wiki/Raj%20Lab%20YAML%20File) for more information. 

# Gaussian Fitting

In order to be precise, two-channel colocalization requires sub-pixel resolution of the centroid of the RNA spots so that colocalization can be as precise as possible. So, the next thing to do is to add a Gaussian fitting processor the image objects. 

(Note, you may want to save all the commands in a script in your data directory so that you can know exactly what you did later). 

2) Instantiating the Gaussian Fitter. You will need to fit two channels, one corresponding to each channel to be colocalized. In this example, we will work with spots in the alexa and gfp channels. The code below creates the gaussian fitting object, improc2.nodeProcs.TwoStageSpotFitProcessedData(), and adds it to all objects in your directory. The update all command actually runs these objects, which performs the fitting. (Note, this take can take several hours/overnight depending on your data-set size).

```
%% Add gaussian fitter

dataAdder = improc2.processing.DataAdder();

unprocessedFittedData = improc2.nodeProcs.TwoStageSpotFitProcessedData();

dataAdder.addDataToObject(unprocessedFittedData, 'alexa', 'alexa:Fitted')
dataAdder.addDataToObject(unprocessedFittedData, 'gfp', 'gfp:Fitted')

dataAdder.repeatForAllObjectsAndQuit();
improc2.processing.updateAll
```

# The TwoChannelColocalizer Class

Once your image objects have completed the gaussian fitting, you are ready to create the TwoChannelColocalizer class and add it to your image objects. 

3) Creating the idMap.

The idMap is a custom struct that tells the TwoChannelColocalizer your experimental design. It consists of two fields, idMap.names and idMap.channels, as shown in the example below. 

``` 
idMap.channels = {'alexa', 'gfp'};
idMap.names = {CHAN1 NAME, CHAN2 NAME}; % e.g., {'odds', 'evens'}

```

Ideally, instead of hard coding this, you will load it from the YAML file. See the worked example at the bottom of this script. 

The idMap pairs the channels with the corresponding names of the probes tested in your experiment. Note that the first channel (CHAN1) put into the idMap serves as the reference channel against which you can check all information about colocalizations across the two channels. You can still extract data on the second channel (CHAN2), but it won't contain the spot ID or characteristics of the corresponding CHAN1 spots. This asymmetry in information will be corrected in a later version of TwoChannelColocalizer.

4) Adding the TwoChannelColocalizer

Add the TwoChannelColocalizer in the same way the Gaussian fitter is added--note that it requires the idMap. 

```
twoChanLabel = 'twoChanColoc'; % this is the node label--it can be whatever you want

dataAdder = improc2.processing.DataAdder();
dataAdder.addDataToObject(improc2.nodeProcs.TwoChannelColocalizer(idMap), idMap.channels, twoChanLabel);
dataAdder.repeatForAllObjectsAndQuit();

improc2.processing.updateAll();
```

Congratulations! You are done. You can now extract the data any way you want and analyze it as you will. For your convenience, a sample script below shows the basic steps. 


# Visual inspection of colocalized spots

6) Using twoChannelSpotInspector

After you've completed spot colocalization, now it's time to convince yourself that the colocalizations you're detecting are real! Pick a few random cells from your dataset and note their array and object numbers. For example, in this example dataset, we're considering EDIT HERE. Navigate to your data folder and proceed:

Get the objectHandle for a cell to inspect

```

tools = improc2.launchImageObjectTools;
tools.navigator.tryToGoToArray(5);
tools.navigator.tryToGoToObj(3);

objectHandle = tools.objectHandle;

```

Now identify the TwoChannelColocalizer class node name that you want to inspect. For example, in this dataset we're using a node named 'twoChan1'.

```

colocNode = 'twoChan1';
twoChannelSpotnspector(objectHandle, colocNode)

```

EDIT IMAGE
![Screen Shot 2016-06-30 at 11.32.05 AM.png](https://bitbucket.org/repo/gRe7Bo/images/113148055-Screen%20Shot%202016-06-30%20at%2011.32.05%20AM.png)

* Use the "Up Z" and "Down Z" buttons to navigate between planes. 
* Use the magnifying glass icons on the tool panel to zoom in and out
* Circles are bold when a called spot is most in focus in the viewed plane, and they are regular, or slimmer, when the spot is called but out of focus by one plane up or down.
* Circles are overlaid on the guide and SNP channels when colocalized in the snpNode