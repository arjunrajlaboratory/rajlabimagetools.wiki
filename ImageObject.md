# Motivation

This package pertains to the following data analysis problem. The experimenter collects raw data in the form of microscopy images of certain fields of view. Images are collected for multiple channels, for example a nuclear stain, transmission, and several fluorescence stains (in our lab usually single-molecule RNA-FISH). Each field of view contains a few regions of interest (ROIs), such as biological cells, that the scientist wishes to analyze separately.

The image analysis itself may consist of several steps, with the results of later calculations possibly depending on the results of earlier analysis. For example, we might computationally identify RNA molecules of two different genes from spots in two different fluorescent dye channels. Later, we may ask if the RNA molecules of the two different genes are co-locolized in space. If we for some reason go back and adjust how the RNA molecules were identified, we would like the software to be aware that the downstream calculation must be redone and provide a means of performing that recalculation. We would also like to add certain kinds of human aided image processing.

The core of rajlabimagetools is made up of:

* A data structure, one for each ROI, to store for each analysis step: what type of analysis it was and what parameters were used, what other data the analysis depends on, and what are the results of the calculation.

* A set of tools to view and manipulate the above data structures.

# The Data Structure

The most important part of the data structure is a [directed acyclic graph](http://en.wikipedia.org/wiki/Directed_acyclic_graph). Here is an example graph from a typical use case:

![untitled.png](https://bitbucket.org/repo/gRe7Bo/images/3449611553-untitled.png)

If you followed the [worked example](https://bitbucket.org/arjunrajlaboratory/rajlabimagetools/wiki/workedExample), you saw how to produce this kind of graph, but for a simpler example.

The graph represents the following story:

* We segmented an ROI corresponding to a cell and stored the definition of that ROI in the ImageObject node. 

* We have raw images available in three channels: "cy", "tmr", and "dapi". 

* We ran image processing to estimate the location of the cell nucleus based on the "dapi" nuclear stain image and stored that data in the node "nuclearMask." 

* We ran computer image processing on the "cy" and "tmr" channel images to determine the location and number of single RNA spots and stored that data in nodes "cy:Spots" and "tmr:Spots." 

* We then used computer processing to assess the extent to which the cy-channel RNA spots are spatially close to the tmr-channel RNA spots, stored in the "colocalization" node. 

* Lastly, since automatic RNA detection is occasionally imperfect, we would like to be able to manually inspect the RNA detection and say whether the algorithm did a good job or not. This is a purely manual task, and the results are stored in the "cy:threshQC" and "tmr:threshQC" nodes.

# Specification

Every node in the graph contains the following:

1. A unique label string (ex: "imageObject", "cy:Spots")

2. connectivity information to other nodes

3. a piece of *data*

There are three types of data that can be contained in a node:

* `improc2.dataNodes.ImageObjectBaseData`  contains information that defines the ROI in the field of view that the data structure pertains to. Contained only in the root node: "imageObject".

* `improc2.dataNodes.ChannelStackContainer` contains information necessary to find the raw image associated to a particular channel, as well as fields into which the raw image data itself can be inserted. As a convenience, it also contains a field into which the ROI definition can be inserted. This data is used exclusively in the nodes representing each imaging channel. In our example: "cy", "tmr", "dapi"

* `improc2.interfaces.NodeData`: All nodes except the base image object node and the dedicated channel nodes must contain data of this type. Any NodeData must at least define the types of data it depends on, descriptions of the reasons for depending on them, and a boolean flag indicating whether or not this piece of data needs to be updated. In our example, the nodes: "cy:Spots", "tmr:Spots", "nuclearMask", "cy:threshQC", "colocalization", and "tmr:threshQC" all contain NodeData in their data field. 

`improc2.interfaces.ProcessedData` is a *subtype* of NodeData for data that represents and stores the results of computer image processing. In addition to defining all what a NodeData must define, ProcessedData must also define what it means to "run" that particular image processing step. In our example, the data in the nodes: "cy:Spots", "tmr:Spots", "nuclearMask", and "colocalization" are all ProcessedData, but "cy:threshQC" and "tmr:threshQC" are simply NodeData since they store the results of manual human inspection.

In the current implementation of rajlabimagetools, these data structures are saved to disk as Matlab objects and are as such directly accessible to any user. However, we would strongly discourage direct manipulation of the graph by the user. Instead, restrict yourself to using the tools we provide, described below.

# Low level tools to manipulate the data structure

## Creating the data structure

`improc2.buildImageObject` creates bare Image Objects we use, with just a root imageObject node and the dedicated channel nodes, given an ROI mask and information necessary to find the corresponding raw images (the directory and the identifier for the field-of-view). More commonly use:

```
#!matlab

>> improc2.segmentGUI.SegmentGUI
```
within a directory that contains images to launch a GUI that lets you define ROIs, and creates and saves bare Image Objects.  

## Image Object Tools


