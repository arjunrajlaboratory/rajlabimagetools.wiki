## The problem this package attempts to solve

This package pertains to the following data analysis problem. The experimenter collects raw data in the form of microscopy images of certain fields of view. Images are collected for multiple channels, for example a nuclear stain, transmission, and several fluorescence stains (in our lab usually single-molecule RNA-FISH) in the same field of view. Each field of view contains a few regions of interest (ROIs), such as biological cells, that the scientist wishes to analyze separately.

The image analysis itself may consist of several steps, with the results of later calculations possibly depending on the results of earlier analysis. For example, we might computationally identify RNA molecules of two different genes from spots in two different fluorescent dye channels. Later, we may ask if the RNA molecules of the two different genes are co-locolized in space. If we for some reason go back and adjust how the RNA molecules were identified, we would like the software to be aware that the downstream calculation must be redone and provide a means of performing that recalculation.

The core of rajlabimagetools is made up of:

* A data structure, one for each ROI, to store for each analysis step: what type of analysis it was and what parameters were used, what other data the analysis depends on, and what are the results of the calculation.

* A set of tools to view and manipulate the above data structures.

## The Data Structure

The most important part of the data structure is a [directed acyclic graph](http://en.wikipedia.org/wiki/Directed_acyclic_graph). Here is an example graph from a typical use case:

![untitled.png](https://bitbucket.org/repo/gRe7Bo/images/3449611553-untitled.png)

If you followed the [worked example](https://bitbucket.org/arjunrajlaboratory/rajlabimagetools/wiki/workedExample), you saw how to produce this kind of graph. 

Each node in the graph contains the following:

1. A unique label string (ex: "imageObject", "cy:Spots")

2. connectivity information to other nodes

3. a piece of *data*

There are three possible types of data that can be stored in a node:

1. Image Object Base Data. It contains information that defines the ROI in the field of view that the data structure pertains to. Used only in the root node: "imageObject"

2. Image Stack Containers. These