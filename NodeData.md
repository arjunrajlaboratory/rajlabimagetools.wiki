
# Node Data

As defined in the [introduction to the Image Object](https://bitbucket.org/arjunrajlaboratory/rajlabimagetools/wiki/ImageObject), all data added to the graph must be of type `NodeData`. 

## Example: A minimal node data.

Here is an example of a minimal user-defined data object that could be inserted into the Image Object graph:

```
#!matlab
... Contents of MinimalData.m ...

classdef MinimalData < improc2.interfaces.NodeData
    
    properties
        needsUpdate = false
    end
    
    properties (Constant = true)
        dependencyClassNames = {};
        dependencyDescriptions = {};
    end
    
    methods
    end
    
end
```

which can be instantiated as follows:
```
#!matlab
>> testData = MinimalData()

ans = 

  MinimalData with properties:

               needsUpdate: 0
      dependencyClassNames: {}
    dependencyDescriptions: {}
```

This data by default does not need updating, and does not depend on anything (empty `dependencyClassNames` and `dependencyDescriptions`). The object contains no other information.

Since this object has no dependencies, it can only be added as a root node to the Image Object graph. It can have children but no parents. 

## Example: A quality control node data

A more meaningful Node Data like what follows can be used to store the results of manual inspection of the results of automated RNA spot finding:

```
#!matlab
... Contents of SpotsAreGoodData.m ...

classdef SpotsAreGoodData < improc2.interfaces.NodeData
    
    properties
        spotsAreGood = 'NA' % other options are 'yes', 'no'.
        needsUpdate = true
    end
    
    properties (Constant = true)
        dependencyClassNames = {'improc2.interfaces.ProcessedData'};
        dependencyDescriptions = {'the processing step to manually inspect'};
    end
    
end
```

This object stores a string indicating whether a person has judged an automated processing step to have been successful. It is defined to depend on a parent node that contains said automatically processed data (`improc2.interfaces.ProcessedData` is the parent class of all automatically processed data). It also describes in words what this dependency is about.

A node with this data can only be added as a child of exactly one `ProcessedData`-containing node. If that `ProcessedData` is re-set or run, the data in this quality control node will be flagged for updating. 

Like most NodeData you will be interested in, this one is by default flagged for update. Whatever program (probably a GUI) that allows users to inspect RNA spot processing must set `needsUpdate = false` when the user inspects the particular `ProcessedData` this node is linked to.

# Processed Data

`ProcessedData` is a subtype (subclass) of `NodeData` that defines what it means to run an image processing step.

## Example: A minimal processed data.

This example illustrates the minimum possible that a class must define to qualify as `ProcessedData`:

```
#!matlab
classdef MinimalProcessedData < improc2.interfaces.ProcessedData
    
    properties
        needsUpdate = false
    end
    
    properties (Constant = true)
        dependencyClassNames = {};
        dependencyDescriptions = {};
    end
    
    methods
        function dataAfterProcessing = run(initialData)
            dataAfterProcessing = initialData;
        end
    end
end
```

This class has a run method defined, but it does nothing. Since it has no dependencies, this data can only be added as a new root node in the Image Object graph.


## Example: a typical processing step on a raw image.

Most definitions of an image processing step that require only a raw image (and perhaps the cropped mask) will follow this template:

```
#!matlab
classdef ExampleProcessedData < improc2.interfaces.ProcessedData
    
    properties
        calculationResults = []
        needsUpdate = true
    end
    
    properties (Constant = true)
        dependencyClassNames = {'improc2.dataNodes.ChannelStackContainer'};
        dependencyDescriptions = {'raw image source'};
    end
    
    methods
        function dataAfterProcessing = run(initialData, imageContainer)
            croppedImage = imageContainer.croppedImage;
            
            initialData.calculationResults = ... some lengthy calculation using the cropped Image ...
            dataAfterProcessing = initialData;
        end
    end
end
```

Note that this data depends on a `ChannelStackContainer` which is where the raw image is stored. This data can therefore only be defined as a child node of one of the dedicated channel nodes in the Image Object. 

The run method takes this raw image container as an additional required argument. It grabs the cropped image from the container, does what are presumably some lengthy calculations, fills the results of those calculation into fields of the data object (in this template example just the one field `calculationResults`), and returns the newly-processed data. 


## Explanation of the steps involved for processing.

As the example above suggests, the usual workflow for carrying out an image processing step within rajlabimagetools takes the following steps:

1. Instantiate an object corresponding to the processing step to carry out. In the above example, you do this by `data = ExampleProcessedData()`. At this time the user can specify any relevant processing parameters. For example, automatic spot finding may require a parameter determining the expected spatial size of a spot. You can think of the `data` at this point as an empty container for the results of a particular image processing step.

2. Add the data object to the Image Object graph using the `dataRegistrar` [Image Object tool](https://bitbucket.org/arjunrajlaboratory/rajlabimagetools/wiki/ImageObject). At this point the image processing step still has not been carried out. 

3. Run the processor using either the `runProcessor` or, more commonly, the "update all" functionality available in the Image Object tools. Then the data in the node you created in step 2 will be replaced with its fully-processed version. 

For many processing steps, that is it. On the other hand, some processor data can be tweaked after processing. For example, it is possible to change the detection threshold for RNA spot finding after running the processor. To do this, get the data, adjust the threshold, and set it back into its node using the `getData` and `setData` Image Object tool methods.






