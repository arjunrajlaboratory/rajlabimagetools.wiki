Hello!

This is a worked example for the blob analysis module within rajlabimagetools. It was designed for the analysis of [nuclear speckles](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC3039535/pdf/cshperspect-NUC-a000646.pdf), but can also work for any sort of imaging blob. Blob Analyzer is situated within [rajlabimagetools](https://github.com/arjunrajlaboratory/rajlabimagetools/wiki) to enable associations with expression or transcription site data from immunoRNA- and DNA-FISH experiments. Distances between transcription sites and the nearest blob can be extracted, as can the features of the nearest blob (size, shape, intensity). 
  
blobAnalyzer was developed by [Allison Cote](allisoncote.com) and Kate Alexander. This wiki was created by Kate, Ally, and Nicholas Biddle, and last updated Feb 2021 by Kate Alexander.
  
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
Extracts data for each blob. The names of the data nodes will need to be edited to reflect your specific data. In the below example, blobs are in 'gfp'; introns are 'alexa'; exons are 'tmr'. Edit extractionDir = '/Users/kaalexa/Desktop/20210212_786O_CCND1rnaFISH/DMSO'; and
bigDataDir = '/Users/kaalexa/Desktop/20210212_786O_CCND1rnaFISH/DMSO'; to reflect the path to your directory. Edit "identifier" to your ID of choice.

## Transcription Site Data Extraction
```
%% Extraction for RNA-FISH data that has data from introns and exons as well as two speckle markers

%% reset data
 
dataAdder = improc2.processing.DataAdder();
unprocessedFittedData = improc2.nodeProcs.TwoStageSpotFitProcessedData();
dataAdder.addDataToObject(unprocessedFittedData, 'gfp', 'gfp:Fitted')
dataAdder.repeatForAllObjectsAndQuit();
improc2.processing.updateAll

%% blob detection, intensity and connections
improc2.blobAnalyzer.addBlobNode('channelsToProcess','gfp', 'nodeLabel','gfp:Blob')
improc2.blobAnalyzer.addBlobIntensityNode('channelsToProcess', 'gfp', 'blobNode', 'gfp:Blob', 'nodeLabel','gfp:IntensitiesFromGfpBlob')
improc2.blobAnalyzer.addBlobConnectionNode('tmralexa:TxnSites', 'gfp:Blob', 'nodeLabel', 'gfp:blobConnections')
improc2.blobAnalyzer.addAreBlobsGood_annotation()

extractionDir = '/Users/kaalexa/Desktop/20210212_786O_CCND1rnaFISH/DMSO';
bigDataDir = '/Users/kaalexa/Desktop/20210212_786O_CCND1rnaFISH/DMSO';
%% extract transcription site data
clearvars -except bigDataDir extractionDir

%% desired name of output file
txnSiteFileName = '/txnSiteData';

%% exon then intron channels
eichannels = {...
    'tmr','alexa'};
identifier = 'DMSO';

%% blob nodes
blobNode1 = {'gfp:Blob'};

%% intensity nodes
intensity1fromBlob1 = {'gfp:IntensitiesFromGfpBlob'};

%% connection nodes
connectionsBlob1 = {'gfp:blobConnections'}; 

%% file name and openning file
outNameTxnSite = strcat(strcat(extractionDir, char(txnSiteFileName)), '.txt');
fileIDTxn = fopen(outNameTxnSite,'w');

%% pixel size
pixel = 0.13;

%% print out header
%% transcription site and object data
fprintf(fileIDTxn, 'arrayNumber\t');
fprintf(fileIDTxn, 'objectNumber\t');
fprintf(fileIDTxn, 'nucleusArea\t');
fprintf(fileIDTxn, 'intronX\t');
fprintf(fileIDTxn, 'intronY\t');
fprintf(fileIDTxn, 'intronZ\t');
fprintf(fileIDTxn, 'intronIntensity\t');
fprintf(fileIDTxn, 'exonX\t');
fprintf(fileIDTxn, 'exonY\t');
fprintf(fileIDTxn, 'exonZ\t');
fprintf(fileIDTxn, 'exonIntensity\t');
fprintf(fileIDTxn, 'normTxnSiteIntensity\t');
fprintf(fileIDTxn, 'numExonSpots\t');

%% data from blobNode1 and connections
fprintf(fileIDTxn, 'dists1\t');
fprintf(fileIDTxn, 'areaNearest1\t');
fprintf(fileIDTxn, 'perimeterNearest1\t');
fprintf(fileIDTxn, 'centroidNearestX1\t');
fprintf(fileIDTxn, 'centroidNearestY1\t');
fprintf(fileIDTxn, 'eccentricityNearest1\t');
fprintf(fileIDTxn, 'extentNearest1\t');
fprintf(fileIDTxn, 'normIntensity1Nearest1\t');
fprintf(fileIDTxn, 'blobAreas1\t');
fprintf(fileIDTxn, 'blobPerimeters1\t');
fprintf(fileIDTxn, 'blobEccentricities1\t');
fprintf(fileIDTxn, 'blobExtents1\t');
fprintf(fileIDTxn, 'numBlobs1\t');
fprintf(fileIDTxn, 'totalBlobArea1\t');
fprintf(fileIDTxn, 'totalBlobPerimenter1\t');
fprintf(fileIDTxn, 'normIntensity1Blob1\t');



fprintf(fileIDTxn, 'identifier\t');
fprintf(fileIDTxn, '\n');

tools = improc2.launchImageObjectTools;

while tools.iterator.continueIteration
    %% take only objects that have 'isGood' box checked
    if (~tools.annotations.getValue('isGood'))
        tools.iterator.goToNextObject();
        continue;
    end
    
    if (~tools.annotations.getValue('areBlobsGood'))
        tools.iterator.goToNextObject();
        continue;
    end
    
    arrayNumber = tools.navigator.currentArrayNum();
    objectNumber = tools.navigator.currentObjNum();
    
    %% txn site intron data
    intronX = tools.objectHandle.getData(strcat(eichannels(1), eichannels(2), ':TxnSites')).IntronXs;
    intronY = tools.objectHandle.getData(strcat(eichannels(1), eichannels(2), ':TxnSites')).IntronYs;
    intronZ = tools.objectHandle.getData(strcat(eichannels(1), eichannels(2), ':TxnSites')).IntronZs;
    intronIntensity = tools.objectHandle.getData(strcat(eichannels(1), eichannels(2), ':TxnSites')).IntronIntensity;
    intronIntensity = intronIntensity';
    
    %% take only cells with active transcription sites
    if isempty(intronX)
        tools.iterator.goToNextObject();
        continue;
    end
    
    %% txn site exon data
    exonX = tools.objectHandle.getData(strcat(eichannels(1), eichannels(2), ':TxnSites')).ExonXs;
    exonY = tools.objectHandle.getData(strcat(eichannels(1), eichannels(2), ':TxnSites')).ExonYs;
    exonZ = tools.objectHandle.getData(strcat(eichannels(1), eichannels(2), ':TxnSites')).ExonZs;
    exonIntensity = tools.objectHandle.getData(strcat(eichannels(1), eichannels(2), ':TxnSites')).Intensity;
    exonIntensity = exonIntensity';
    
    %% exon intensities for normalization
    totalExonIntensities = tools.objectHandle.getData(strcat(eichannels(1),':Fitted')).getFittedSpots.amplitude;
    
    %% number of exon spots
    numExonSpots = tools.objectHandle.getData(strcat(eichannels(1), ':Spots')).getNumSpots;

    %% distance to nearest blob for blobNode1
    dists1 = tools.objectHandle.getData(connectionsBlob1).distanceToNearestBlob.*pixel;
    dists1 = dists1';
    
    %% characteristics of nearest blob for blobNode1
    areaNearest1 = double(tools.objectHandle.getData(connectionsBlob1).areaOfNearestBlob).*pixel;
    perimeterNearest1 = tools.objectHandle.getData(connectionsBlob1).perimeterOfNearestBlob.*pixel;
    centroidNearestX1 = tools.objectHandle.getData(connectionsBlob1).centroidsOfNearestBlobX;
    centroidNearestY1 = tools.objectHandle.getData(connectionsBlob1).centroidsOfNearestBlobY;
    eccentricityNearest1 = tools.objectHandle.getData(connectionsBlob1).eccentricityOfNearestBlob;
    extentNearest1 = tools.objectHandle.getData(connectionsBlob1).extentOfNearestBlob;
    
    %% median characteristics of all blobs for blobNode1
    blobAreas1 = double(median(tools.objectHandle.getData(blobNode1).blobAreas)).*pixel; 
    blobPerimeters1 = median(tools.objectHandle.getData(blobNode1).blobPerimeters).*pixel;
    blobEccentricities1 = median(tools.objectHandle.getData(blobNode1).blobEccentricities);
    blobExtents1 = median(tools.objectHandle.getData(blobNode1).blobExtents);
    blobCentroidsX1 = tools.objectHandle.getData(blobNode1).blobCentroidsX;
    blobCentroidsY1 = tools.objectHandle.getData(blobNode1).blobCentroidsY;
    totalBlobArea1 = tools.objectHandle.getData(blobNode1).totalBlobArea;
    totalBlobPerimeter1 = tools.objectHandle.getData(blobNode1).totalBlobArea;
    numBlobs1 = tools.objectHandle.getData(blobNode1).numberOfBlobs;
    
    %% normalized intensities of all blobs for blobNode1
    medianIntensity1Blob1 = median(tools.objectHandle.getData(intensity1fromBlob1).blobMedianIntensities);
    notBlobIntensity1Blob1 = tools.objectHandle.getData(intensity1fromBlob1).nuclearNotBlobMedianIntensities;
    normIntensity1Blob1 = medianIntensity1Blob1./notBlobIntensity1Blob1;
    
    
    %% nuclear area
    nucleusArea = double(tools.objectHandle.getData(blobNode1).nucleusArea).*pixel;
    
    if ~isempty(intronX)
        %% data is output as one line per transcription site
        for i=1:length(intronX)
            
            %% calculate normalized exon transcription site intensity
            normTxnSiteIntensity = exonIntensity(i)./median(totalExonIntensities);
            
            %% find the intensity of the nearest blob for blobNode1
            %% to do, get the index of nearest blob from blobNode and get that index from blobMedianIntensities
            intensity1Blob1 = tools.objectHandle.getData(intensity1fromBlob1).blobMedianIntensities;
            index1 = find(blobCentroidsX1 == centroidNearestX1(i));
            normIntensity1Nearest1 = intensity1Blob1(index1)./notBlobIntensity1Blob1;
            
            %% write transcription site and object data
            fprintf(fileIDTxn, '%d\t', arrayNumber);
            fprintf(fileIDTxn, '%d\t', objectNumber);
            fprintf(fileIDTxn, '%f\t', nucleusArea);
            fprintf(fileIDTxn, '%f\t', intronX(i));
            fprintf(fileIDTxn, '%f\t', intronY(i));
            fprintf(fileIDTxn, '%f\t', intronZ(i));
            fprintf(fileIDTxn, '%f\t', intronIntensity(i));
            fprintf(fileIDTxn, '%f\t', exonX(i));
            fprintf(fileIDTxn, '%f\t', exonY(i));
            fprintf(fileIDTxn, '%f\t', exonZ(i));
            fprintf(fileIDTxn, '%f\t', exonIntensity(i));
            fprintf(fileIDTxn, '%f\t', normTxnSiteIntensity);
            fprintf(fileIDTxn, '%f\t', numExonSpots);
            
            %% write data from blobNode1 and connections
            fprintf(fileIDTxn, '%f\t', dists1(i));
            fprintf(fileIDTxn, '%f\t', areaNearest1(i));
            fprintf(fileIDTxn, '%f\t', perimeterNearest1(i));
            fprintf(fileIDTxn, '%f\t', centroidNearestX1(i));
            fprintf(fileIDTxn, '%f\t', centroidNearestY1(i));
            fprintf(fileIDTxn, '%f\t', eccentricityNearest1(i));
            fprintf(fileIDTxn, '%f\t', extentNearest1(i));
            fprintf(fileIDTxn, '%f\t', normIntensity1Nearest1);
            fprintf(fileIDTxn, '%f\t', blobAreas1);
            fprintf(fileIDTxn, '%f\t', blobPerimeters1);
            fprintf(fileIDTxn, '%f\t', blobEccentricities1);
            fprintf(fileIDTxn, '%f\t', blobExtents1);
            fprintf(fileIDTxn, '%d\t', numBlobs1);
            fprintf(fileIDTxn, '%d\t', totalBlobArea1);
            fprintf(fileIDTxn, '%d\t', totalBlobPerimeter1);
            fprintf(fileIDTxn, '%f\t', normIntensity1Blob1);
            
            
            fprintf(fileIDTxn, '%s\t', identifier);
            fprintf(fileIDTxn, '\n');
        end
    end

    tools.iterator.goToNextObject()
    
end

%% close file
fclose(fileIDTxn);
```
This will output a tab-delimited text file where each row represents one transcription site as follows
```
arrayNumber	objectNumber	nucleusArea	intronX	intronY	intronZ	intronIntensity	exonX	exonY	exonZ	exonIntensity	normTxnSiteIntensity	numExonSpots	dists1	areaNearest1	perimeterNearest1	centroidNearestX1	centroidNearestY1	eccentricityNearest1	extentNearest1	normIntensity1Nearest1	blobAreas1	blobPerimeters1	blobEccentricities1	blobExtents1	numBlobs1	totalBlobArea1	totalBlobPerimenter1	normIntensity1Blob1	identifier	
1	1	2494.960000	297.579674	121.280942	14.000000	0.009438	297.941514	121.175103	14.000000	0.005523	5.913588	441.000000	0.530179	0.520000	0.520000	294.500000	124.500000	0.000000	1.000000	1.432137	1.300000	1.255391	0.744611	0.742857	63	1316	1316	1.503120	DMSO	
1	2	1185.470000	256.392842	152.960041	14.000000	0.010399	256.836184	153.059613	15.000000	0.005413	12.422521	389.000000	0.022662	3.120000	2.219239	257.166667	154.250000	0.832730	0.685714	1.703569	1.170000	1.217315	0.763197	0.735000	46	857	857	1.515295	DMSO	
1	2	1185.470000	243.749928	156.792662	19.000000	0.007511	243.918442	156.847712	20.000000	0.006259	14.363480	389.000000	0.479722	0.650000	0.703848	240.800000	160.400000	0.765092	0.833333	1.585579	1.170000	1.217315	0.763197	0.735000	46	857	857	1.515295	DMSO	
1	3	2279.550000	189.603738	88.720236	16.000000	0.006086	189.413701	88.876889	17.000000	0.003278	5.228281	394.000000	0.702897	13.000000	7.868499	182.590000	94.770000	0.925873	0.328947	1.502784	1.560000	1.439239	0.730297	0.750000	57	1190	1190	1.546142	DMSO	
1	3	2279.550000	197.971031	136.188907	17.000000	0.006930	198.579367	136.808310	18.000000	0.001531	2.442279	394.000000	0.060093	11.180000	4.590782	199.418605	138.790698	0.698573	0.735043	2.090692	1.560000	1.439239	0.730297	0.750000	57	1190	1190	1.546142	DMSO	
1	3	2279.550000	197.401943	139.022551	19.000000	0.005371	197.978975	138.903673	19.000000	0.003946	6.293692	394.000000	0.012817	11.180000	4.590782	199.418605	138.790698	0.698573	0.735043	2.090692	1.560000	1.439239	0.730297	0.750000	57	1190	1190	1.546142	DMSO	
1	4	1228.370000	81.836951	124.273395	12.000000	0.002764	82.281835	123.629642	12.000000	0.001617	2.555409	246.000000	0.060502	27.690000	15.692388	86.643192	129.976526	0.881136	0.322727	1.452893	1.300000	1.147696	0.735230	0.750000	
```
