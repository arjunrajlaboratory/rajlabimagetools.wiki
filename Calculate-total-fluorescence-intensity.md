# Worked example: Calculate total fluorescence intensity across a cell for a particular channel
Not a particularly good example (like, I wouldn't use total fluorescence intensity to calculate fluorescence intensity for RNA FISH data), but whatever, you get the point.

Step 1: Run the [rajlabimagetools worked example](https://github.com/arjunrajlaboratory/rajlabimagetools/wiki/workedExample) to get some data and do the basic first step data processing.

Step 2: Add the processor that calculates total fluorescence intensity to the image objects.
```
dataAdder = improc2.processing.DataAdder();
unprocessedFittedData = improc2.nodeProcs.TotalIntensityProcessedData();
dataAdder.addDataToObject(unprocessedFittedData, 'tmr', 'tmr:TotalIntensity');
dataAdder.repeatForAllObjectsAndQuit();
```


If you want to make sure your processor got added to the image objects, run this command:
```
improc2.viewImageObjectDataGraph();
```

Step 3: Run the new processor.
```
improc2.processing.updateAll();
```

Step 4: Extract the data and write to CSV.
```
extractor = improc2.launchDataExtractor();
extractor.extractFromProcessorData('TMR_intensity', 'summedIntensity', 'tmr:TotalIntensity')
extractor.extractAllToCSVFile('intensities.csv');
```


A few notes on how the processor works and things to watch out for. The processor will give you the total fluorescence intensity (pixel values) over the region defined by the cell mask. It takes the maximum such value across all z, meaning that it gives you the intensity from the plane with the highest intensity. **Be careful using this method!** There is always a camera background, and if your signals are low, variability from cell to cell in total fluorescence intensity will be dominated by variability in the size of the cell. A better metric in that case would be mean fluorescence intensity, which you can get by dividing by the area. Background subtraction can also be done, but is also prone to noise. The best solution is to just get higher signals!