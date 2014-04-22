This repository contains some of the image processing tools we use in the [Raj Lab](http://rajlab.seas.upenn.edu) primarily to analyze single molecule RNA-FISH data. 

# Getting Started

Follow the link to get step by step [installation instructions](https://bitbucket.org/arjunrajlaboratory/rajlabimagetools/wiki/Installation). We also have written out a  [worked example using included data](https://bitbucket.org/arjunrajlaboratory/rajlabimagetools/wiki/Installation)

# Installation

## Software Requirements

This software runs in Matlab. It is known to work in R2013a and later, and on both Windows and Macs. To install the repository you must also have a working installation of [Mercurial](http://mercurial.selenic.com).

## Step by step install

Choose a directory where you would like the software to live. On a Mac, this will often be:
```
~/Documents/MATLAB/
```

Change directory to the directory you have chosen.
```
$ cd ~/Documents/MATLAB/
```

And run the following to install
```
$ hg clone https://bitbucket.org/arjunrajlaboratory/rajlabimagetools
```
Don't worry if this takes some time. It will complete in about a minute or so. The software installs itself as a subdirectory.
```
$ ls
rajlabimagetools
```
Now we need to add the software to your Matlab path. Launch Matlab however you usually do. Then from the command window run:
```
#!matlab

>> addpath ~/Documents/MATLAB/rajlabimagetools/
>> savepath
```
This permanently adds rajlabimagetools to your matlab path. 

## Testing your installation

You can do a quick test of the installation by running:

```
#!matlab

>> improc2.launchThresholdGUI_test
```

Or a more formal set of tests by running:
```
#!matlab
>> improc2.testSuite; dentist.testSuite
```
This will take several minutes to run and will output a lot of text to your console. No reason to be alarmed unless the tests stop and give an error message.