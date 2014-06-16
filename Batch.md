There are batch processing tools that facilitate adding data, running processors, updating ImageObjects, and creating summarized comma-separated tables from an entire collection of Image Objects, such as what you might have stored on disk.

## Batch add data nodes to a collection

If you want to add the same data node to all image objects in a collection, launch the DataAdder:

```
#!matlab
>> dataAdder = improc2.processing.DataAdder();
```

To add a piece of data, run:

```
#!matlab
>> dataAdder.addDataToObject(data, parentNodeLabels, newNodeLabel)
```

which requires the same arguments as the `registerNewData` method of `tools.dataRegistrar` (see [documentation](https://bitbucket.org/arjunrajlaboratory/rajlabimagetools/wiki/ImageObject)). 

To view how all the existing and newly-added data fit together, run:
```
#!matlab
>> dataAdder.view();
```

Lastly, to repeat the data adding action for all Image Objects in the collection run:

```
#!matlab
>> dataAdder.repeatForAllObjectsAndQuit()
```

It is possible to add multiple pieces of data with just one Data Adder, using a call like this:

```
#!matlab
>> dataAdder = improc2.processing.DataAdder();
>> dataAdder.addDataToObject(data1, parents1, label1)
>> dataAdder.addDataToObject(data2, parents2, label2)
...
>> dataAdder.repeatForAllObjectsAndQuit()
```

*Note:* If you ask the data adder to add a data node to an object but the object already has a node with the same label and has data of the same class as the add request, the Data Adder will ignore your add request. If the existing data has the same label but is of a different class, it will fail with an error. As a result, you can run the same DataAdder script multiple times on the same directory without fear of overwriting data. 

## Updating all Image Objects

To update (i.e. run) the `ProcessedData` nodes in all image objects in the current directory use:

```
#!matlab
>> improc2.processing.updateAll();
```

## Shortcut for conventional Rajlab image processing

The most common image processing in the Rajlab is to process the "trans" channel as a transmission image, the "dapi" channel to extract a nuclear mask, and process all other channels as though they have RNA fish spots. Importantly we also need threshold quality control data for all RNA channels. To add all of these nodes and process them for a collection of bare Image Objects (Objects that have had no data added to them), run:

```
#!matlab
>> improc2.processImageObjects();
```


## Summarizing data into a CSV file.

After processing and manual adjustment, one often wants to extract a tabular summary containing data from every Image Object in the collection. We almost always want the count of RNA spots for each channel, for example. 

The DataExtractor is the tool for the job:
```
#!matlab
>> extractor = improc2.launchDataExtractor();
    Reading data file: ...
```

### Extracting from Data Nodes

Specify each item you wish to extract using a call to the extractor's `extractFromProcessorData` method (which despite its name can be used to extract data from any `NodeData`, processor-related or not):

```
#!matlab
>> extractor.extractFromProcessorData(columnName, whatToExtract, nodeLabel, ..optionalArgs..)
```

We'll go through input arguments from last to first:

`nodeLabel` and the optional class name argument are used in exactly the same way as the arguments to `tools.objectHandle.getData` (documented [elsewhere](https://bitbucket.org/arjunrajlaboratory/rajlabimagetools/wiki/ImageObject)) to locate a particular node in the Image Object graph.

`whatToExtract` can be either a string or a function handle. If it is a string, the extractor will interpret that the data in the node has a field with that name, and will extract its value. If it is a function handle, the extractor will apply that function to the data in the node and save the result. Most often the function of interest is a method of the class that the data is an instance of. Whether you supply a string or a function, the return value must be a scalar number, a scalar boolean or a single string. The extractor cannot extract arrays.

`columnName` is the name you want to give the column corresponding to these values in the final extracted table. 

As an example,
```
#!matlab
>> extractor.extractFromProcessorData('cy RNAcount', @getNumSpots, 'cy:Spots')
```
instructs the extractor that the summary table should include the value of the getNumSpots method of the data in the node labelled "cy:Spots", and that this column should be named "cy RNAcount".

This command:
```
#!matlab
>> extractor.extractFromProcessorData('cell volume', 'volume', 'imageObject', 'CellVolumeData')
```
instructs the extractor to search the Image Object tree for a node with data of type `CellVolumeData`, take the value of this data's `volume` field, and that the resulting column in the summarized table should be named "cell volume".

### Extracting from the Image Object

For some situations it is necessary to extract data that is inherent to the ImageObject rather than to the data nodes that were added during processing. To extract directly from the ImageObject, use the extractor's "extractFromObj" method:

```
#!matlab
>> dataExtractor.extractFromObj(columnName, whatToExtract)
```
As before the, the `columnName` will be the name of the resulting column in the final extracted data. When extracting from the object, `whatToExtract` must be a function handle for a function that takes the ImageObjectHandle as its argument and returns a single value. 

The most common reason to extract from the object itself is to get some property related to the ImageObject's mask, usually its area. Here's how you would specify creating a column in the output called "area" with the ImageObject's area:

```
#!matlab
>> getObjArea = @(objH) sum(sum(objH.getCroppedMask()));
>> dataExtractor.extractFromObj('area', getObjArea);
```

### Performing the extraction

Once you've specified all the extractions you want, run:

```
#!matlab
>> extractor.extractAllToCSVFile(csvfileName)
```
where `csvfileName` is a string with the name of the desired output csv file. 


For a working example, see the unit test:
```
#!matlab
>> edit improc2.launchDataExtractor_test
```
