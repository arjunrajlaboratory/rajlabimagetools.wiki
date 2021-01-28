This repository contains some of the image processing tools we use in the [Raj Lab](http://rajlab.seas.upenn.edu) primarily to analyze single molecule RNA-FISH data. 

# Getting Started

We have written out step by step [installation instructions](https://github.com/arjunrajlaboratory/rajlabimagetools/wiki/Installation) and a [worked example](https://github.com/arjunrajlaboratory/rajlabimagetools/wiki/workedExample) using data bundled with the installation.

# Getting the latest version

Once you've installed rajlabimagetools, to get the latest version, navigate to your installation directory in the terminal and run:

```
$ git pull https://github.com/arjunrajlaboratory/rajlabimagetools.git
```

# Documentation

* [Installation instructions](https://github.com/arjunrajlaboratory/rajlabimagetools/wiki/Installation)

* [Worked example](https://github.com/arjunrajlaboratory/rajlabimagetools/wiki/workedExample)

* [3D spot visualizer](https://github.com/arjunrajlaboratory/rajlabimagetools/wiki/workedExample#markdown-header-visualizing-the-spot-calls-and-locations-in-individual-planes)

* [Data structure and low-level tools](https://github.com/arjunrajlaboratory/rajlabimagetools/wiki/ImageObject)

* [Defining custom data and image processing steps](https://github.com/arjunrajlaboratory/rajlabimagetools/wiki/NodeData)

* [Batch processing tools](https://github.com/arjunrajlaboratory/rajlabimagetools/wiki/Batch)

* [Bundled GUIs](https://github.com/arjunrajlaboratory/rajlabimagetools/wiki/IncludedGUIs)

* [SNP FISH](https://github.com/arjunrajlaboratory/rajlabimagetools/wiki/SNPFISH%20Colocalization%20User%20Guide)

* [SNP FISH 3D spot viewer](https://github.com/arjunrajlaboratory/rajlabimagetools/wiki/SNPFISH%20Colocalization%20User%20Guide#markdown-header-visual-inspection-of-colocalized-snp-spots)

* [Two color colocalization](https://github.com/arjunrajlaboratory/rajlabimagetools/wiki/Two-Channel%20Colocalization)

* [Two color colocalization 3D spot viewer](https://github.com/arjunrajlaboratory/rajlabimagetools/wiki/Two-Channel%20Colocalization#markdown-header-visual-inspection-of-colocalized-spots)

* [Transcription Sites Analysis](https://github.com/arjunrajlaboratory/rajlabimagetools/wiki/Transcription%20Site%20Analysis)

* [Expansion Microscopy + RNA FISH (ExFISH) Worked Example](https://github.com/arjunrajlaboratory/rajlabimagetools/wiki/Expansion%20Microscopy%20+%20RNA%20FISH%20(ExFISH)%20Worked%20Example)

* [Blob Analyzer](https://github.com/arjunrajlaboratory/rajlabimagetools/wiki/Blob-Analyzer)

* [Semi-manual measurement of distance from transcription site to speckle](https://github.com/katealexander/distanceToSpeckle-semiManual)

* [Calculate total fluorescence intensity](https://github.com/arjunrajlaboratory/rajlabimagetools/wiki/Calculate-total-fluorescence-intensity)

# Compatibility

If you created image objects with the version of rajlabimagetools existing prior to May 15th, 2014, they used a different underlying data structure. Go to the [compatibility repository](https://github.com/arjunrajlaboratory/imagetoolscompatibility/wiki/Home) and follow the instructions to convert any saved data that uses the older image object.

# RNA Spot Finding in Tiled Images

rajlabimagetools contains a sub-package devoted to analyzing tiled images for RNA spots. See its [documentation](https://github.com/arjunrajlaboratory/rajlabimagetools/wiki/Dentist).

# License

We have not figured this out yet. Please assume for now no right to distribute copies or modifications of this software. Point them here instead.

# Contributors

The image tools have been an effort in the Rajlab since even before it formally existed. 

People who have made major contributions (thousands of lines of code) to past and present versions of the code:

* Arjun Raj

* Marshall Levesque

* Gautham Nair

* Matthew MacLean

* Paul Ginart

# Code from external sources:

The handy function dlmcell.m written by Roland Pfister is included here but was originally obtained from the matlab file exchange at:
```
#!html

http://www.mathworks.com/matlabcentral/fileexchange/25387-write-cell-array-to-text-file/content/dlmcell.m
```