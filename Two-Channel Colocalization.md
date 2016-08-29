[TOC]

# Introduction
Much of this page is adapted from the SNPFISH Colocalization Guide.

This guide will quickly detail the steps needed to two-channel colocalization, e.g., for odds-evens experiments or for colocalization of a single channel with spot-like autofluorescence. You can download a sample data set to play with here: [Two-Channel Example Data](https://bitbucket.org/arjunrajlaboratory/snpfish_worked_example/downloads) TO EDIT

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

