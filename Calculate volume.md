A worked example calculating volume using data bundled with this software, and instructions for calculating volume on any image objects.

# Important note

To correctly calculate volume, it is extremely important to segment cells accurately. We use a Phalloidin stain that causes the cytoplasm of our cells to fluoresce, which allows us to accurately outline all the nooks, crannies, and processes of our cells. A good brightfield image can also do the trick. Simply circling the cells without attention to detail will lead to a significant overestimation of the volume.

# Example with provided data

If your installation of the software ended up in ~/Documents/MATLAB/rajlabimagetools, the example data is located in:
```
~/Documents/MATLAB/rajlabimagetools/+improc2/+tests/+volumedata
```

To access and load the data into memory, from any folder run the following:
```
>> improc2.tests.cleanupForTests;
>> collection = improc2.tests.volumedata.collectionOfProcessedVolumeObjects();
>> tools = improc2.launchImageObjectBrowsingTools(collection);
```

Define the spacing between planes in the raw data z-stack (here, we used a step size of 0.25µm):
```
>> zPlaneSpacing = 0.25;
```

Define the camera pixel size (for our camera, each pixel is 0.125µm x 0.125µm):
```
>> xyPixelWidth = 0.125;
```

Specify the channel used to image the highly abundant “volume guide gene”. We used GAPDH as our guide gene, and we imaged it in the NIR channel.
```
>> highDensitySpotsChannel = 'nir';
```

Initialize the volume processor for all objects (in the example case, we only have one object). This creates a node called ‘volume’ that depends on the ‘imageObject’, ‘dapi’, and ‘nir’ nodes:
```
>> dataAdder = improc2.processing.DataAdder(collection);
>> dataAdder.addDataToObject(improc2.nodeProcs.VolumeFromRnaPoints(zPlaneSpacing,xyPixelWidth),{'imageObject','dapi',highDensitySpotsChannel},'volume');
>> dataAdder.repeatForAllObjectsAndQuit();
```

Calculate volume for all objects. Note that this can take some time, depending on the size of the cell. For the example data, this calculation will take approximately 20 minutes to run.
```
>> improc2.processing.updateAll(collection);
```

Now we can examine the data:
```
>> tools = improc2.launchImageObjectTools(collection);
>> tools.iterator.goToFirstObject
>> volumeData = tools.objectHandle.getData('volume');
```

The volume in cubic microns:
```
>> volumeData.volumeRealUnits
```

Display the contour of the top of the cell:
```
>> volumeData.showShell
```

All of this data is stored in memory, not written to disk. See below for how to write to disk.

# Calculating volume for any dataset

Begin by navigating to a directory of data files that have been processed through our analysis pipeline (see the [worked example](https://bitbucket.org/arjunrajlaboratory/rajlabimagetools/wiki/workedExample)).

The next steps are very similar to above, but note that this WILL write to disk. See the test code at the end of this section for other options. The following code calculates volume for all data files in the folder in which it is run.
```
>> improc2.tests.cleanupForTests;

>> dataFiles = improc2.utils.ImageObjectDataFiles();
>> onDisk = improc2.utils.FileBasedImageObjectArrayCollection(dataFiles);
>> dataAdder = improc2.processing.DataAdder(onDisk);

>> zPlaneSpacing = 0.25;
>> xyPixelWidth = 0.125;

>> highDensitySpotsChannel = 'nir';

>> dataAdder.addDataToObject(improc2.nodeProcs.VolumeFromRnaPoints(zPlaneSpacing,xyPixelWidth),{'imageObject','dapi',highDensitySpotsChannel},'volume');
>> dataAdder.repeatForAllObjectsAndQuit();

>> improc2.processing.updateAll(onDisk);
```

Finally, extract volume data. Note that this will only work if volume data has been written to disk.
```
>> extractor = improc2.launchDataExtractor();
>> extractor.extractFromProcessorData('high-concentration RNA count',@getNumSpots,'nir:Spots');
>> extractor.extractFromProcessorData('cell volume','volumeRealUnits','volume');
>> extractor.extractAllToCSVFile('~/Desktop/CountsAndVolume.csv')
```

For some other options and more detailed examples, see the test page (assuming your installation is in ~/Documents/MATLAB/rajlabimagetools):
```
>> edit ~/Documents/MATLAB/rajlabimagetools/+improc2/+nodeProcs/VolumeFromRnaPoints_test.m
```
