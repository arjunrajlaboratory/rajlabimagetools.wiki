
These are the GUIs included with rajlabimagetools:

## Segmenting

This is used to create the Image Objects collection:

```
#!matlab
>> improc2.segmentGUI.SegmentGUI()
```

## Adjusting RNA detection thresholds

This is the most often used GUI in our lab. Within a directory that contains image objects, run:

```
#!matlab
>> improc2.launchThresholdGUI();
```

The GUI is built out of reusable pieces, which you can look at by reading its code and the associated `_test.m` files of the various components.

## Grouping image objects.

This simple tool allows the user to group image objects into subgroups within a field-of-view. Can be of interest to label cells belonging to a colony. The group labels are integers, and are automatically output when using the `DataExtractor` to create summary tables. Launch the grouping GUI from within a folder that contains image objects as follows:

```
#!matlab
>> improc2.launchObjectGroupingGUI()
```

Say yes when prompted to create a groupings annotation. To group cells, simply draw a circle that contains them. To ungroup cells, draw circles that contain only each cells centroid, one by one.
