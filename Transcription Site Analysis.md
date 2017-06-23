# Transcription Site GUI #

This GUI assists with analysis of transcription sites as a postprocessing tool. It requires that all data already be segmented, processed and thresholded as can done by following the [worked example](https://bitbucket.org/arjunrajlaboratory/rajlabimagetools/wiki/workedExample). The GUI allows the user to pass both intron and exon images or just the exon images. **EDIT:** The new version of the GUI also allows for intron OR exon transcription sites. This is for datasets comprised of a combination of intronexon, exononly AND/OR intrononly transcription sites. 

## Launch GUI ##

The normal GUI is launched by the command:

```
#!Matlab

improc2.txnSites2.launchGUI(exonChannelName, IntronChannelName)
```

The intronorexon GUI is launched by the command:

```
#!Matlab

improc2.txnSites2.launchGUI(exonChannelName, intronChannelName, 'intronorexon', true)
```

A 'dir' parameter followed by the path to the images and .mat files can be passed in order to run the GUI from any directory.

```
#!Matlab

improc2.txnSites2.launchGUI(exonChannelName, intronChannelName, 'dir', pathToImages)
```

This field may be left blank in which case the current directory is used. 

The variable exonChannelName should be a string with the conventional name for dye colors (‘alexa’, ‘tmr’, ‘cy’, ‘nir’, ‘gfp’). The same is true for intronChannelName, though you may also use the string ‘none’ to call the GUI if only exon images were taken.

When called, it will begin fitting a Gaussian to each of the spot in the specified channel. The resulting data tree will appear something like this with fitted data nodes for the intron and exon channels specified

![FittedNodes.png](https://bitbucket.org/repo/gRe7Bo/images/1360309494-FittedNodes.png)

## The GUI ##
![Screen Shot 2015-06-19 at 2.42.26 PM.png](https://bitbucket.org/repo/gRe7Bo/images/2289060899-Screen%20Shot%202015-06-19%20at%202.42.26%20PM.png)

Most of buttons are fairly intuitive. The intron/exon adjust boxes take number inputs and adjust the brightness of one relative to the other. To select a transcription site simply click on the image at a point near the site. The GUI will automatically locate the nearest exon and intron spot, draw a circle around the exon spot, and will use the exon spot as a guide to check if the intron spot colocalizes. The command window will let you know how many of your spots are colocalized. If there are no intron spots above the manually set threshold, the command window will inform you that there are no intron spots (please check below for the per click feedback that the GUI provides). In the transcription site data node are the x-y coordinates of each selected intron and exon spot, the amplitude of the fitted gaussian (which corresponds to the intensity of the spot in arbitrary units) and the coordinates and amplitude of colocalized spots. The colocalized data is just the subset of data stored in exons that also colocalized with the intron data. After manually checking each image object the data tree will look like this. 
![Screen Shot 2015-06-22 at 9.18.20 AM.png](https://bitbucket.org/repo/gRe7Bo/images/2597489862-Screen%20Shot%202015-06-22%20at%209.18.20%20AM.png)

## Per Click Feedback ##
Once the user clicks on a point on the image, a few lines of text will appear in the command window of MATLAB:

- “A total of _ spots added” #This line tells you how many spots have been identified as transcription sites and added by the user (every spot the user clicks on will be added to the node regardless of colocalization!). These spots’ data will be available for extraction later.

- “A total of _ spots colocalized” #This line tell you how many of the spots added are colocalized according to the processor.

- “This spot is/is not colocalized” #This line tells you whether the last spot you clicked on is colocalized or not.

Every click will yield feedback for the user. Feedback might be different for different types of transcription sites and different buttons pressed.
## The Data ##

To examine the data, first launch the image object tools by the command:

```
#!Matlab

tools = improc2.launchImageObjectTools();
```


The data values can be obtained through the command

```
#!Matlab

tools.objectHandle.getData(‘alexatmr:TxnSites’)
%Note - change ‘alexatmr’ to exon channel followed by intron channel. If there are only exons, the node is labeled with only the exon channel, i.e. ‘alexa:TxnSites’
```
## Data Extraction ##

The ExtractTxnSiteData function that is now part of the rajlabimagetools can be used to extract txnsites data. Please update your rajlabimagetools folder using the "hg update" command to be able to use this function. This function should be used after the data has been processed using the TxnSites2 GUI. The table output that this function generates will contain number of spots, X-coordinates, Y-coordinates, and intensities of the exon channel and intron channel (optional), and the number and intensities of the identified transcription sites (either coloc or exononly). There is also an option to extract the exact points that the user clicked on while processing the data instead of the closest exon Xs and Ys. 

The usage of the function is described below.
 
Usage: 
```
#!Matlab
ExtractTxnSiteData(outputMethod, typeTxnSite, varargin)
```
where:

- outputMethod can either be 'molten' or 'solid'

- typeTxnSite can either be 'exonintron' (for colocalized transcription sites), or 'exononly' (for exon only transcription sites)

- varargin: The third and fourth inputs need to be the exon channel name and intron channel name (although the intron channel name is only needed if the user wants to extract exononly data). The channel names should be strings with the conventional name for dye colors (‘alexa’, ‘tmr’, ‘cy’, ‘nir’, ‘gfp’). After the channel names, the user has an option to provide 'getClickedPoints' as the last input in order to include the coordinates of the actual user clicked points in the output table along with the exon and intron coordinates.

Example: 

```
#!Matlab
ExtractTxnSiteData('molten', 'exonintron', 'alexa', 'tmr', 'getClickedPoints')
```
will output a molten format table with the data from the alexatmr:TxnSites node, and the coordinates of the actual points that the user clicked.

```
#!Matlab
ExtractTxnSiteData('solid', 'exononly', 'alexa')
```
will output a solid format table with data from the node alexa:TxnSites.

## Old Extractor ##

Alternatively, the following chunk of code can be used to extract data in a solid format table. This was Andrew's (?) old code.
```
#!Matlab

contents = dir('data*');
tools = improc2.launchImageObjectTools;
iterator = tools.iterator;

numberOfObjects = 0;
for i = 1:numel(contents)
    load(contents(i).name);
    numberOfObjects = numberOfObjects + numel(objects);
end

objectNumbers = [];
ArrayNumbers = [];
GeneExonSpots = [];
GeneIntronSpots = [];
GeneTxnSites = [];
GeneTxnIntensity = [];
GenemRNAintensity = []; %intensity of a typical gene mRNA (exons)
for i = 1:numberOfObjects
    if(~tools.annotations.getValue('isGood'))
        iterator.goToNextObject;
        continue;
    end
    ArrayNumbers = [ArrayNumbers, tools.navigator.currentArrayNum];
    objectNumbers = [objectNumbers, tools.navigator.currentObjNum];

    x=(tools.objectHandle.getData('alexa:Spots').regionalMaxValues>...
        tools.objectHandle.getData('alexa:Spots').threshold);
    GeneExonSpots = [GeneExonSpots, numel(find(x))];
    x=(tools.objectHandle.getData('tmr:Spots').regionalMaxValues >...
       tools.objectHandle.getData('tmr:Spots').threshold);
    GeneIntronSpots = [GeneIntronSpots, numel(find(x))];

    GeneTxnSites = [GeneTxnSites, numel(tools.objectHandle.getData('alexatmr:TxnSites').ColocXs)];
    intensity = tools.objectHandle.getData('alexatmr:TxnSites').ColocIntensity;
    if(numel(intensity) == 0)
        GeneTxnIntensity = [GeneTxnIntensity, 0];
    else
        GeneTxnIntensity = [GeneTxnIntensity, mean(intensity)];
    end
    x = tools.objectHandle.getData('alexa:Fitted').getFittedSpots;
    Amp = zeros(numel(x), 1);
    for j = 1:numel(x)
        Amp(j) = x(j).amplitude;
    end
    if(numel(Amp) > 0)
        GenemRNAintensity = [GenemRNAintensity, median(Amp)];
    else
        GenemRNAintensity = [GenemRNAintensity,0];
    end
    iterator.goToNextObject;
end

BigTable = table(ArrayNumbers’, objectNumbers’, GeneExonSpots’, GeneIntronSpots’, ...
   GeneTxnSites’, GeneTxnIntensity’, GenemRNAintensity’) 

```

***Note - the Gaussian fitter for improc2 uses the function im2double which scales the raw data as a fraction of the maximum possible value for uint16 inputs. The end result is that the intensity output is a scaled value and therefore to convert it back to an intensity value, you must multiply it by 2^16-1